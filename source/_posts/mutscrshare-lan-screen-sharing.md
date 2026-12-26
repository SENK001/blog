---
title: MutScrShare：把 Windows 屏幕低延迟投到局域网另一端
date: 2026-12-27 01:05:00
tags: [C++, 屏幕共享, FFmpeg, 网络编程]
categories: [系统编程]
description: 一台 Windows 分享，另一台电脑或 Android 手机直接看：DXGI 采集、FFmpeg 硬件编码、UDP 组播加 Reed-Solomon FEC，以及那些真实做过的取舍。
cover: images/covers/mutscrshare.jpg
---

> 项目地址：[SENK001/MutScrShare](https://github.com/SENK001/MutScrShare)（GPL-3.0-or-later）

有时需要把电脑画面给同一局域网里的另一台设备看，又不想经过公网、登录账号或者装一个庞大的软件。于是想自己走一遍“从抓一帧到显示出来”的整条链路，就有了 MutScrShare：只面向 Windows 分享端，但可以给 Windows（Qt）和 Android 观看的局域网屏幕共享工具。

![MutScrShare Windows 端主界面](/images/posts/mutscrshare-windows.jpg)

## 整条链路

```
DXGI Desktop Duplication 抓屏
        ↓
FFmpeg 硬件 / 软件编码（H.264 / HEVC / AV1）
        ↓
36 字节包头 + 1164 字节符号 = 1200 字节数据报
        ↓
Reed-Solomon FEC + UDP 组播（239.255.23.11:6007）
        ↓
Qt 观看端 / Android MediaCodec 接收端
```

另外还有一条单播控制信道（默认端口 6008）：客户端丢包或刚加入时，可以主动请求一个关键帧，而不用干等下一个周期关键帧。

## 采集与编码

采集用 DXGI Desktop Duplication，可以选择显示器，鼠标指针会合成进画面。拿到桌面纹理后交给 FFmpeg 编码：

- **硬件优先**：AMD AMF、NVIDIA NVENC、Intel QSV、MediaFoundation；
- **软件兜底**：libx264 与 SVT-AV1，AV1 还用了实时 / 屏幕内容模式。

每个码流包都带编码格式标识，观看端据此选择对应的解码器，能用 D3D11VA 硬解就走硬解。编码器默认是“自动”，程序启动时会探测本机可用的后端。

最花时间也最有意思的是 **GPU 零拷贝**：用 AMF 编码时，桌面纹理先经过 D3D11 VideoProcessor 转成 NV12，然后直接在 GPU 上编码，避免每帧读回内存再上传。目前这条路径只在 AMD 核显上实测通过；选其它编码器会走经典的 CPU 路径，GPU 初始化失败也会自动回退。QSV、NVENC、MediaFoundation 的零拷贝还留在 TODO 里，需要对应硬件来验证——这类东西不跑真机没法写“已完成”。

## 传输：为什么是组播 + FEC

屏幕共享很怕重传带来的延迟抖动。TCP 的可靠性在这里不一定划算：等一个丢失的包重传回来，播放端可能已经卡了好几帧。MutScrShare 的选择是：

- **UDP 组播**：一份数据可以同时给多台观看端，分享端不维护连接状态；
- **Reed-Solomon FEC**：默认每 16 个数据块加 4 个校验块（k=16, r=4），在 GF(256) 上做编码，能直接恢复一定范围内的丢包，不必等一个 RTT；
- **发包节拍控制**：按码率限制发送节奏，减少突发流量造成的丢包；
- **单播反馈信道**：丢包超出纠错能力时，客户端请求一个新的关键帧，尽快重新同步。

代价也很明确：组播要求分享端选对网卡（有虚拟网卡时尤其重要），手机和电脑要在同一子网，路由器得允许组播；控制端口被防火墙挡住时，画面会退化成等 5 秒一次的周期关键帧，首次出现会变慢。这些网络现实问题都写进了 README。

![MutScrShare Android 接收端](/images/posts/mutscrshare-android.jpg)

## 两个观看端

Windows 端的观看窗口用 Qt 6：等比缩放且最大只到 1:1，不会把 720p 硬拉大；支持窗口置顶、双击全屏和延迟指示。还有一个容易被忽略的细节：通过 `WDA_EXCLUDEFROMCAPTURE` 让观看窗口自己不被抓屏，这样同一台机器上开“分享 + 观看”回环时，不会出现镜像套娃。

Android 接收端复用了同一套协议、包头和 FEC 实现，用 `MediaCodec` 低延迟解码 H.264 / HEVC / AV1，并在 Wi-Fi 下申请 `MulticastLock`。播放界面是全屏 TextureView，单击隐藏/显示浮层，双指缩放 1×–5×，放大后可以单指拖动。端上只负责“收、恢复、解码、显示”，分辨率、帧率、码率都由分享端决定。

## 怎么确认它真的在工作

这类实时管线最怕“看起来有画面，其实一直在丢帧”。项目的 `tests/` 里放了一组独立可执行文件，覆盖不同层次：

| 可执行文件 | 验证内容 |
| --- | --- |
| `fec_selftest` / `reassembly_test` | Reed-Solomon 编解码、乱序重组，可指定丢包率（默认 30%） |
| `regression_tests` | 协议 / FEC / 乱序 / 重启重同步 / 解析 / 客户端生命周期 |
| `pipeline_selftest` / `headless_autotest` | 真实采集 → 编码 → 组播回环 → 解码的完整链路 |
| `capture_timing` / `cursor_test` / `gpu_probe` | 采集耗时、指针合成、D3D11/AMF 能力探测 |

健康的标准不只是“能出画面”，而是 `delivered == decoded` 且 `drops=0`；测试程序会据此返回退出码。自测在 1080p 下给出的端到端延迟大约在 13–30 ms（取决于编码器和机器，属于自测结果，不代表所有设备）。需要排查时可以用 `MSS_FPS_LOG` 打开逐帧耗时日志，或用 `AUTOTEST_ENC=x264|amf|svtav1` 切换编码器、用 `AUTOTEST_NOGPU=1` 走 CPU 路径做对照。

## 还没做的，和已知的限制

- 当前是**纯视频**，没有音频转发；
- 面向可信局域网，**没有传输加密**（组播是明文）；
- 一次只分享一个输出，没有多显示器同时分享；
- 仅支持 Windows 分享端（DXGI、D3D11、`SetWindowDisplayAffinity` 都是 Windows 的东西）；
- SVT-AV1 在笔记本 APU 上 1080p 大约 26 fps，想流畅还是优先硬件 H.264/HEVC；SVT-AV1 的按需关键帧也还需要单独验证。

许可证选了 GPL-3.0-or-later，原因和依赖有关：FFmpeg 构建启用了 x264（GPL），Qt 6 是 LGPL-3.0，可整体转为 GPLv3。如果以后想换成宽松协议，得先把 x264 去掉并处理 Qt 的构建方式。

从一月份的 ScreenShare（DXGI + 组播 + JPEG）到九月份开始重写，这一路的收获是：实时系统的“快”不是少写代码换来的，而是每一层都清楚自己丢了什么、等了多久、什么时候该放弃重传。接下来最想补的是其它厂商编码器的 GPU 零拷贝真机验证，以及把“丢包 → 请求关键帧 → 恢复”这条反馈链做更严格的数据记录。
