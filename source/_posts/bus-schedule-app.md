---
title: 班车查询 v1.1.1：小工具怎样做成完整 App
date: 2026-12-27 00:35:00
tags: [Android, Kotlin, Room, AI]
categories: [Android]
description: 一个只做班车时刻的小应用，如何补齐桌面 Widget、数据导入导出、AI 识图、测试、CI 与发布流程——以及为什么它仍然保持“小而单模块”。
cover: images/covers/bus.jpg
---

> 项目地址：[SENK001/Bus](https://github.com/SENK001/Bus)（MIT）· 发布：[v1.1.1](https://github.com/SENK001/Bus/releases/tag/v1.1.1)

班车查询大概是今年我做得最“小”也最完整的一个 Android 项目：没有视频管线，不碰内核，只解决一件事——把常用的班车线路和发车时刻放在手边，打开就知道下一班什么时候走。

但它反而让我完整走了一遍“小工具的产品化”：从 5 月的 v1.0.0 到 12 月的 v1.1.1，补上了桌面 Widget、导入导出、AI 识图导入、深色模式、测试和 CI，也克制住了“要不要拆模块 / 上 DI / 用 Navigation”的冲动。

## 它现在能做什么

- **线路管理**：新建、编辑、删除线路（名称、起点、终点）；
- **时刻管理**：给线路添加发车时间，自定义的滚轮时间选择器，列表里编辑或删除；
- **下一次发车**：每张线路卡片显示下一次发车时间，时刻页高亮下一班并显示倒计时；所有界面在每分钟开始时刷新；
- **收藏与默认线路**：线路按“默认 → 收藏 → 最新”排序；
- **桌面 Widget**：RemoteViews 集合 Widget 列出所有线路和它们的下一班时间，点击某一行直接进入对应的时刻表；数据变化、回到前台、以及按下一班时间设置的 Alarm 都会触发刷新；
- **导入 / 导出**：把所有数据以 Base64 编码的 JSON（version 2）复制到剪贴板，也能从剪贴板导入；导入会校验字段和 `HH:mm`、跳过非法项、合并重复线路、保证最多一个默认线路，并报告导入 / 跳过条数；
- **AI 识图导入**：选一张时刻表截图，可附带说明，发给 OpenAI 兼容的多模态接口；返回的 JSON 经过校验、归一化和去重后先预览，确认后才合并进数据库；
- **模型设置**：可以配置 base URL、模型名和 API Key；base URL 必须是 HTTPS，Key 用 Android Keystore 的 AES-GCM 密钥加密，绝不写日志。默认接的是 DeepSeek 的 `deepseek-flash`，也可以换成别的兼容服务。

## 架构：一个 Activity，够用就好

```
MainActivity
  └── QueryFragment（手动子 Fragment 导航）
        ├── RouteListFragment
        ├── ScheduleListFragment
        ├── AddEditRouteFragment
        ├── AddEditScheduleFragment
        ├── AiImportFragment
        └── SettingsFragment
Home screen
  └── BusWidgetProvider + BusWidgetService
```

没有 DI 框架，没有 Navigation Component，只有一个 `AddEditRouteViewModel` 用来在配置变化时保住线路表单，其余都是 Fragment 本地状态。这不是偷懒：以这个体量，手动返回栈和 `FragmentResult` 更直接，也更容易读懂。

数据层是 Room（schema v2）：

```
routes(id, name, origin, destination, isFavorite, isDefault)
schedules(id, routeId → routes.id ON DELETE CASCADE, departureTime)
```

`departureTime` 存严格 `HH:mm` 字符串，`exportSchema = true` 导出 schema 历史，后续改表要写 Migration。

## “下一次发车”是纯函数

这类时间逻辑最容易在跨午夜、非法输入和边界时间上出错，所以所有计算都被抽到了 `com.senk.bus.data.NextDeparture`，不依赖 Android API，由 JVM 单测覆盖（13 个用例）：

- `parseMinutes` / `format` / `isValid`；
- `minutesUntil(from, to)` 支持跨午夜；
- `nowHHmm`；
- 非法时间返回 `-1`，而不是抛异常。

界面每分钟刷新一次，Widget 则用 Alarm 按下一班的时刻安排刷新——系统会在合适的时候唤醒 Widget provider，而不是让 RemoteViews 自己“实时更新”。

## AI 识图导入的几个细节

把一张图片丢给模型让它“提取班车时刻”并不难，难的是识别结果能不能安全地进数据库。这条链路被拆成了几段：

1. **截图准备**：`ScreenshotEncoder` 从系统 photo picker 的 URI 读图，按需缩成 JPEG data URL；**长截图会被切成 1600×1600 以内的重叠瓦片**（`ScreenshotTiling`，纯几何计算，单独测试），保证没有一行文字被拦腰截断，也不会因为采样把字缩没；
2. **请求**：`AiClient` 发 HTTPS Chat Completions 请求，处理 Bearer、HTTP 错误和超时，并映射成用户能看懂的本地化错误；
3. **解析**：`AiScreenshotProtocol` 解析返回的 JSON，校验线路和时间、去除同一批里的重复项；
4. **合并**：预览确认后交给 `RouteImporter`，它同时服务剪贴板导入和 AI 导入，在一个事务里合并线路和时刻，并保留已有的收藏 / 默认标记。

Key 的处理也是有意设计的：`ApiKeyCipher` 用 Android Keystore 的 AES-GCM 加解密，`AiSettingsStore` 存密文；界面不把 Key 拼进日志，`SettingsFragment` 只允许 HTTPS 的 endpoint。第三方模型能看到的只有用户主动发送的截图内容，这一点比功能本身更重要。

## 发布也是一条工程链路

`versionCode = 100101` / `versionName = 1.1.1` 是静态的，发版是一个明确步骤：改这两个值 → commit → 打 `v*` tag。Release 默认不签名，只有本地提供 `RELEASE_KEYSTORE_FILE` 等四个环境变量才会签名；CI 在 push / PR 时跑 `assembleDebug`、`test`、`lintDebug`，在 `v*` tag 上用仓库 Secrets 构建签名包并发布 APK 到 GitHub Releases。仓库里没有 keystore。

另外，`AGENTS.md`（以前叫 `CLAUDE.md`）记录了项目快照、目录、构建与验证命令、发布流程；`README.md` 和 `docs/README_CN.md` 分别有英文 / 中文说明。5 月的 v1.0.0、12 月的 v1.1.0 和 v1.1.1 都有对应的 tag 和 Release。

## 局限

- **AI 识图需要联网**和第三方模型服务；离线时其余功能完整可用；
- 界面只有简体中文；
- `minSdk 29`（Android 10+），没有适配更老的设备；
- 识别准确率取决于模型和截图质量，所以流程里必须保留“先预览、再确认”这一步。

一个只查班车的小 App，最后收获了 Widget、Room 迁移、Keystore 加密、模型协议解析、截图切分和完整的发布流水线。**“小”从来不是少做工程化的理由**，反而因为范围小，才有机会把每一步都做干净。
