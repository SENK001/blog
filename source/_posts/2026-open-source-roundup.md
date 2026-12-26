---
title: 2026 年开源盘点：我的十一个公开仓库
date: 2026-12-27 01:30:00
tags: [开源, 年度总结, GitHub]
categories: [随笔]
description: 从 Win32 消息钩子到相册、屏幕共享、FAT32 工具与 R8 反混淆，盘点我在 GitHub 上公开的十一个项目，以及它们背后的几条主线。
cover: images/covers/roundup-2026.jpg
sticky: true
---

> 博客上一篇文章还是 2024 年 9 月写的 Windows Hook，这一停就是两年多。趁着年底把 GitHub 上的仓库重新梳理了一遍，先交一份“2026 年作业”。

## 先说结论

从 2024 年第一个公开项目仓库算起，到现在 GitHub 上一共有 **11 个项目仓库**（不算这个博客）。它们不像十一个独立的练习，更像最近两年学习路线的切片：

- 一条线往**底层**走：Win32 消息钩子 → FAT32 文件系统 → 屏幕采集/编码 → 自研传输协议；
- 一条线往**端上**走：MediaStore 照片墙 → 相册应用 → 班车查询；
- 还有一条线是**顺手做的小工具**：SQLite 查看器、浏览器新标签页、R8 反混淆。

2026 年明显做得更多、也更完整。上半年的项目还停留在“功能能跑就行”；到 9 月之后，慢慢形成了一套固定习惯——先写清楚 README 和边界，再补测试/自检，接着打 tag、发 Release，最后才放上 GitHub。这个变化比多写了多少行代码更有价值。

## 十一个仓库一览

| 项目 | 语言 | 它是做什么的 | 最近状态 |
| --- | --- | --- | --- |
| [Gallery](https://github.com/SENK001/Gallery) | Kotlin | Android 相册：GL 自绘查看器、动态照片、端侧智能分类 | Apache-2.0，持续更新中 |
| [Bus](https://github.com/SENK001/Bus) | Kotlin | 班车查询：时刻管理、桌面 Widget、AI 识图导入 | v1.1.1 |
| [Mediastore-viewer](https://github.com/SENK001/Mediastore-viewer) | Kotlin | 基于 Compose 的 MediaStore 媒体浏览器与 GL 照片墙 | 2026-06 |
| [MutScrShare](https://github.com/SENK001/MutScrShare) | C++ | Windows 局域网低延迟屏幕共享 + Android 接收端 | baseline_0.1.3 |
| [ScreenShare](https://github.com/SENK001/ScreenShare) | C++ | 第一代屏幕共享：DXGI + UDP 组播 + JPEG | v1.1.0 |
| [AndroidDatabaseViewer](https://github.com/SENK001/AndroidDatabaseViewer) | C++ / Qt | 基于 adb 的 Android SQLite 只读调试查看器 | v0.1.0 |
| [SQLiteViewer](https://github.com/SENK001/SQLiteViewer) | Java / JavaFX | 本地 SQLite 数据库浏览器 | v1.1.1 |
| [vdb](https://github.com/SENK001/vdb) | C | 类 adb 架构的 FAT32 虚拟磁盘桥接工具 | 2026-05 |
| [DesktopShow](https://github.com/SENK001/DesktopShow) | C++ | 用 Win32 消息钩子，双击桌面空白处隐藏/显示图标 | 2024-09 首发 |
| [SenkNewTab](https://github.com/SENK001/SenkNewTab) | Vue | Chrome 新标签页扩展：时钟、天气、搜索、待办 | 2026-06 |
| [retrace-web](https://github.com/SENK001/retrace-web) | Node / EJS | 把 R8 / ProGuard mapping 和堆栈放到网页里反混淆 | 2026-05 |

## 桌面与系统：从 Hook 到屏幕共享

**DesktopShow** 是被一个很具体的需求逼出来的：用动态壁纸时，希望双击桌面空白处就能隐藏图标。后来发现得用 `SetWindowsHookEx` 往其他进程注入消息钩子，于是有了 DLL + Win32 桌面程序的组合。项目很小，但它是第一次走通“写代码 — 写文章 — 开源”的闭环（见 [Windows Hook 技术：dll注入消息钩子](/2024/09/26/message-hook/)）。

**ScreenShare** 是今年 1 月的项目：DXGI Desktop Duplication 抓屏，JPEG 压缩后走 UDP 组播发给局域网里的其他机器，配一个可以同时当发送端/接收端的 Win32 界面。到 2 月打完 v1.1.0 后，我越来越不满意它的画质、延迟和丢包表现，于是从 9 月开始重写成了 **MutScrShare**：

- 编码从 JPEG 换成 FFmpeg 的硬件 H.264/HEVC（也支持软件 x264 / SVT-AV1）；
- 传输加入 Reed-Solomon 前向纠错、单播控制信道和按需关键帧；
- 观看端有 Qt 桌面窗口，还补了一个 Android 接收端；
- 采集、编码、组播、解码每一段都有独立自检和回环测试。

**vdb** 是另一条线：用 C 直接解析 FAT32 的镜像文件，并模仿 adb 做成“客户端 + 常驻 daemon”的结构——`vdb mount` 挂载镜像，之后可以 `ls`、`cat`、`pull`、`push`。写它的时候才真正体会到“规范上的 FAT32”和“字节里的 FAT32”差了多少。

## Android：照片与班车

**Mediastore-viewer** 是 5 月的一个小实验：用 Jetpack Compose 浏览 MediaStore，顺便写了 OpenGL 照片墙和 ExoPlayer 预览。它让我摸清了 MediaStore 的边角，也直接催生了 **Gallery**。

Gallery 从 9 月做到 12 月，最后长成了五个模块、几十个文件和一整套 docs 的“大工程”：自建 ContentProvider、GL 自绘大图查看器与视频渲染、动态照片、最近删除、自建相册与收藏、外部选图 API、端侧 ML Kit 智能分类、隐私同意页……中间还经历了一次“把缩略图宫格从 GL 换回普通 View”的返工，理由、取舍和踩坑都在 [Gallery 诞生记](/2026/12/27/gallery-android-album/) 里写了。

**Bus** 则是最“日常”的一个：学校/通勤的班车时刻表，用 Room 存线路和时刻，桌面 Widget 展示下一次发车，再加了一个用多模态模型识别时刻表截图的 AI 导入。1.0.0 在 5 月发布，12 月把它重构到 1.1.1。它让我明白小工具同样值得完整的测试、CI 和发布流程。

## 工具：把重复的麻烦做成工具

调试 Android 数据库时，`adb run-as` 一行行敲太麻烦，7 月先用 JavaFX 写了一个本地 **SQLiteViewer**：打开 .db 文件、看表结构、翻数据、写 SQL，后来打到了 v1.1.1。但它只能看本地文件，和“从手机上拉一个可调试应用的数据库”还隔着几步。

12 月的 **AndroidDatabaseViewer** 把这两件事接了起来：用 Qt 6 重写桌面端，自动发现 adb 设备与可调试应用，通过 `run-as` 拉取主库和 `-wal`/`-journal`，在本地恢复成一个快照再用**只读连接**打开，结构、数据、SQL、图形查询四个标签页都有了。第一天就发了 v0.1.0 的便携包。

另外两个小工具：**retrace-web** 是给 R8/ProGuard 混淆堆栈准备的网页反混淆器——按包名/版本/构建变体查 mapping，没有就上传，然后贴堆栈出结果；**SenkNewTab** 是一个 Manifest V3 的 Chrome 新标签页，玻璃拟态界面，有实时时钟、Open-Meteo 天气、多搜索引擎、常用网站、待办清单和个性化设置。

## 还没公开的

GitHub 之外，本地还有几个在继续打磨的项目：一个用 Rust 重写的 x86_64 教学操作系统、一个自己解析命令行的 Windows shell、一个 Tauri 桌面 Markdown 阅读器，以及一个自研 UDP 传输协议库。等测试、文档和边界都更靠谱一些，再放出来见人。

## 写在最后

翻完这些仓库，最大的感受是：**每个项目都在替下一个项目做准备**。MediaStore 的探索变成 Gallery，Gallery 的验证习惯反哺了后来的工具，ScreenShare 的不足推动了 MutScrShare。公开到 GitHub 也不是终点，而是逼自己把 README、许可、Release 和已知限制写清楚。

接下来会慢慢把博客捡起来，先写这几篇：

- [MutScrShare：把 Windows 屏幕低延迟投到局域网另一端](/2026/12/27/mutscrshare-lan-screen-sharing/)
- [Gallery 诞生记：一个自建 Android 相册的架构与取舍](/2026/12/27/gallery-android-album/)
- [给 Android 数据库做一把只读手术刀：AndroidDatabaseViewer](/2026/12/27/android-database-viewer/)
- [班车查询 v1.1.1：小工具怎样做成完整 App](/2026/12/27/bus-schedule-app/)
- [vdb：用 C 写一个类 adb 的 FAT32 虚拟磁盘桥](/2026/12/27/vdb-fat32-virtual-disk/)

如果这些项目里刚好有你也感兴趣的部分，欢迎到 GitHub 提 Issue 或者直接交流。
