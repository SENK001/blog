---
title: 项目
date: 2026-12-27 00:15:00
---

这里是我在 GitHub 上公开的项目（2026-12-27 整理）。大部分是自己用得上、或者想弄明白某个原理时写的；最近一年的项目都尽量补齐了 README、测试与明确的已知限制。

## Android

### [Gallery](https://github.com/SENK001/Gallery)

一个自建 Android 相册：照片 / 视频宫格、相册分类、GL 自绘大图查看器、动态照片、最近删除、多选、自建相册、外部选图、端侧智能分类。五个模块、十几篇设计文档，Apache-2.0 许可。

`Kotlin` · `Android 16+` · [介绍文章](/2026/12/27/gallery-android-album/)

### [Bus / 班车查询](https://github.com/SENK001/Bus)

只做一件事的班车时刻应用：线路与时刻管理、下一次发车倒计时、桌面 Widget、剪贴板导入导出，以及用多模态模型识别时刻表截图的 AI 导入。最新版本 [v1.1.1](https://github.com/SENK001/Bus/releases/tag/v1.1.1)，MIT 许可。

`Kotlin` · `Room` · `Widget` · [介绍文章](/2026/12/27/bus-schedule-app/)

### [Mediastore-viewer](https://github.com/SENK001/Mediastore-viewer)

Gallery 之前的实验：Jetpack Compose 浏览 MediaStore，加上 OpenGL 照片墙、Coil 与 ExoPlayer，以及可搜索的媒体字段详情。用来摸清 MediaStore 和 GL 照片墙的边角。

`Kotlin` · `Jetpack Compose` · `OpenGL ES`

## 系统与网络

### [MutScrShare](https://github.com/SENK001/MutScrShare)

Windows 局域网低延迟屏幕共享：DXGI Desktop Duplication 采集 → FFmpeg 硬件编码 → 自研 UDP 组播 + Reed-Solomon FEC → Qt / Android 观看端。支持 H.264 / HEVC / AV1、按需关键帧与 GPU 零拷贝（AMF），GPL-3.0-or-later。

`C++` · `FFmpeg` · `Qt 6` · `Android` · [介绍文章](/2026/12/27/mutscrshare-lan-screen-sharing/)

### [ScreenShare](https://github.com/SENK001/ScreenShare)

第一代屏幕共享：DXGI 抓屏 + UDP 组播 + JPEG，Win32/MFC 界面，最新 [v1.1.0](https://github.com/SENK001/ScreenShare/releases/tag/v1.1.0)。后来被 MutScrShare 取代，留作里程碑。MIT 许可。

`C++` · `Win32` · `UDP 组播`

### [vdb](https://github.com/SENK001/vdb)

类 adb 架构的虚拟磁盘桥：用 C 解析并读写 FAT32 虚拟硬盘镜像（`.vhd`），常驻 daemon 通过 TCP 与 CLI 客户端通信，支持 `mount / ls / cat / pull / push / umount`。

`C` · `FAT32` · `TCP` · [介绍文章](/2026/12/27/vdb-fat32-virtual-disk/)

### [DesktopShow](https://github.com/SENK001/DesktopShow)

用 Win32 `SetWindowsHookEx` 的消息钩子 DLL，实现双击桌面空白处隐藏 / 显示桌面图标。配有一篇[技术文章](/2024/09/26/message-hook/)。MIT 许可。

`C++` · `Win32` · `DLL`

## 工具与扩展

### [AndroidDatabaseViewer](https://github.com/SENK001/AndroidDatabaseViewer)

基于 adb 的 Android SQLite 只读调试查看器：自动发现可调试应用、拉取数据库与 WAL/journal 到本地快照，用只读连接查看结构、分页数据、执行 SQL 和图形查询。Qt 6 Widgets + MSVC + CMake + vcpkg，最新 [v0.1.0](https://github.com/SENK001/AndroidDatabaseViewer/releases/tag/v0.1.0)。

`C++` · `Qt 6` · `SQLite` · [介绍文章](/2026/12/27/android-database-viewer/)

### [SQLiteViewer](https://github.com/SENK001/SQLiteViewer)

AndroidDatabaseViewer 的前身：JavaFX 桌面端本地 SQLite 浏览器，可以按目录浏览数据库文件、查看表结构和数据、执行 SQL。最新 [v1.1.1](https://github.com/SENK001/SQLiteViewer/releases/tag/v1.1.1)。

`Java` · `JavaFX` · `SQLite`

### [retrace-web](https://github.com/SENK001/retrace-web)

R8 / ProGuard 混淆堆栈反混淆网页工具：按包名、版本、构建变体查找 mapping，没有就上传，然后还原堆栈。Express + EJS 的小型服务。

`Node.js` · `Express` · `EJS`

### [SenkNewTab](https://github.com/SENK001/SenkNewTab)

Chrome 新标签页扩展（Manifest V3）：实时时钟、Open-Meteo 天气、多搜索引擎切换、常用网站、待办清单与玻璃拟态个性化界面。

`Vue 3` · `Vite` · `Chrome Extension`

## 本站

这个博客本身：Hexo 7 + ShokaX。源文件在 [SENK001/blog](https://github.com/SENK001/blog)，构建后发布到 [SENK001.github.io](https://github.com/SENK001/SENK001.github.io)。

`Hexo` · `ShokaX` · `Markdown`
