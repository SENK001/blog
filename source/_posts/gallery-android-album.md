---
title: Gallery 诞生记：一个自建 Android 相册的架构与取舍
date: 2026-12-27 00:55:00
tags: [Android, Kotlin, 相册, OpenGL]
categories: [Android]
description: 五个模块、自建 ContentProvider、GL 自绘查看器、动态照片与端侧 ML 分类——记录 Gallery 从想法到能日常使用的架构与返工。
cover: images/covers/gallery.jpg
---

> 项目地址：[SENK001/Gallery](https://github.com/SENK001/Gallery)（Apache-2.0）

系统相册已经能看照片，为什么还要自己写一个？一开始只是想弄明白 MediaStore、XMP 和 OpenGL 这些平时被封装起来的细节；等到把 Mediastore-viewer 那个小实验做完，发现“一个完全按自己习惯来的相册”确实还有很多可以做的空间。于是从 2026 年 9 月到 12 月，Gallery 慢慢长成了一个有五个模块、十几篇文档、能日常使用的应用。

## 模块划分：界面和数据分开

```
main（应用壳 / 唯一入口）
 ├── main-ui（界面与 GL）
 │     ├── core-data（数据层）
 │     ├── common-util（无业务依赖的小工具）
 │     └── external-api（对外契约）
 └── external-api
```

- **main** 只做应用壳：隐私同意页是唯一的 LAUNCHER；主 Activity、设置页、外部入口、权限流程和底部导航都在这里，依赖方向是单向的。
- **main-ui** 是所有业务界面：照片 / 相册页、查看器、视频播放、选图、添加到相册、地图，以及 GL 渲染组件。
- **core-data** 是系统媒体库到应用数据接口的转换层：`GalleryProvider`、MediaStore 抓取、相册归类、EXIF/XMP、自建相册、收藏、智能分类。
- **common-util** 只有 Bitmap、显示、日期、坐标转换这类无业务依赖的工具。
- **external-api** 是只含契约的“叶子模块”：`PICK_IMAGE` 与 `VIEW_IMAGE` 两个 action、入参 / 结果 extra 和 Intent 构造函数，第三方集成方也只依赖它。

这种拆法最大的好处不是“模块多”，而是**边界清楚**：UI 不直接查 MediaStore，数据层也不引用界面代码；外面要选图，不需要知道内部换了几次实现。

![Gallery 首次启动的隐私同意页](/images/posts/gallery-privacy.jpg)

## 数据层：一个只读的 Provider，和三个私有小库

主链路是：

```
界面 → ContentResolver → GalleryProvider → MediaStore
                     ← notifyChange（根 URI）
```

界面只通过 `ContentResolver` 查数据，`GalleryProvider` 是应用自建的、`exported=false` 的 ContentProvider，负责把 MediaStore 查询、相册归类和变更通知统一起来。它只读：`insert` / `delete` 直接抛 `UnsupportedOperationException`。

但相册应用总有些“应用自己的状态”，这些没有硬塞进系统媒体库：

- **自建相册**是逻辑集合，成员和名字存在 `CustomAlbumStore`（SharedPreferences + 版本化 JSON），不复制文件；
- **收藏**存在应用私有的 SQLite 里（`gallery_favorites.db`），查询时由 Provider 覆盖 `is_favorite` 列，写入只改自己的库，**不修改系统媒体库**；
- **智能分类结果**也在自己的 SQLite（`gallery_smart_classify.db`），由端侧模型扫描后增量写入。

另外两种写入是明确分开的：把照片“添加”到相机 / 文件夹相册时，走 `MediaWriter` 做真正的媒体库复制（`IS_PENDING` → 流式复制 → 清除 pending）；对外选图时，`ExternalMediaProvider` 提供一个只读代理 URI，调用方拿到的是本应用 authority 下的临时授权地址，而不是直接暴露整个媒体库。

这套设计让“整理照片”和“改系统媒体库”这两件事的边界很清楚，代价是自建数据需要自己维护与 MediaStore 的一致性（比如被删除的媒体要从收藏、分类结果里清掉）。

## GL 用在哪里：一次主动的“返工”

最初缩略图宫格也是用 GL 自绘的，看起来性能很好。但后来发现它并不划算：宫格里的视频时长角标、动态照片标记、多选选择框如果都用 GL 画，无障碍服务很难逐格读取；最终宫格改回了 **RecyclerView + 每格普通 View**，视频封面和缩略图用系统 `loadThumbnail`。

GL 保留在两个真正需要逐帧绘制的地方：

- **大图查看器**：`GLSurfaceView` + 自绘纹理，支持左右翻页（拖动跟手，超过 25% 页宽或甩动速度足够才翻页）、双击 / 双指缩放（1×–5×）、单击切换沉浸、上滑详情面板；相邻页（−1 / +1）会预加载纹理，翻页时两页同屏；
- **视频与动态照片**：OES 纹理渲染视频帧；动态照片长按后在当前页上叠加内嵌视频，松手 / 翻页 / 退出就回到静图。

几个踩过的坑值得记下来：

1. **纹理只在 GL 线程创建和删除**。解码线程产出 Bitmap 后进上传队列，由渲染器在 `onDrawFrame` 里统一上传；淘汰的纹理 ID 也交回 GL 线程删除。GL 上下文重建时整批清空。
2. **缓存容量要按工作集来算**。查看器纹理缓存设为 96 MB，单张纹理按一屏分辨率解码；如果按 4096 上限解码，单张纹理可能到 36 MB 左右，当前页加前后页的工作集会撑爆缓存，LRU 就会每帧互踢，画面在两张纹理之间逐帧闪烁。
3. **GLSurfaceView 不要设背景色**。View 背景画在窗口层，会盖住位于后面的 surface；清屏色统一用 `glClearColor`，并区分“观看底色”和系统的深浅色主题。

## 动态照片与全景

来自相机的动态照片是在 JPEG 尾部塞进一段 MP4。`XmpParser` 负责从 MediaStore 的 XMP 字段判断：

- `GCamera:MotionPhoto`、旧格式 `MicroVideo` / `MicroVideoOffset`；
- `Container:Item` 里的 `Item:Length`，用来算内嵌视频长度；
- `GPano` 全景标记，以及尺寸兜底判断。

播放时不拷贝、不另存：用 `MediaDataSource` 的 `Os.pread` 按偏移读文件尾部那一段，交给 `MediaPlayer` 和 GL 渲染。这样动态照片在相册里始终是一张静态图片，只有长按才“活”过来。

## 端侧智能分类

分类用的是 ML Kit 的打包在设备上的 image-labeling 模型，结果只存在本机数据库，不上传。相册页在「常用」之后按人物 / 动物 / 美食 / 风景 / 建筑 / 车辆 / 植物 / 文档分成八类，只有产生结果之后才显示这些相册。

实现上有意拆了两块纯逻辑出来做单元测试：

- `SmartCategory`：把 ML Kit 的标签精确映射到八个类别，包含“热狗是食物不是动物”这类容易出错的规则和置信度取舍；
- `SmartClassifyPlanner`：从候选照片里挑出“从未识别过”或“修改时间变了”的条目，保证增量识别、不重复跑模型。

识别在主界面处于前台且权限已授予时进行，结果变化通过进程内的 `SharedFlow` 通知相册页——不 notify Provider 的根 URI，避免照片页被拽回顶部重新加载。

## 隐私与对外

隐私是设计输入，不是补丁：

- 首次启动先进入全屏的隐私同意页（它是唯一的 LAUNCHER），未同意不进主界面，也不初始化第三方 SDK；
- `MainActivity` 等内部页面都不 exported，外部只能从透明的 `ExternalEntryActivity` 进入；
- 百度地图的 AK 和 release 签名都从本地 `local.properties` 注入，仓库里只有模板；缺失时地图不可用但不影响构建；
- 所有依赖第三方的内容都在 `THIRD-PARTY-NOTICES.md` 里列出。

## 验证：把“怎么算通过”写下来

Gallery 的 `docs/verification.md` 规定了每次改动的最小门禁：`assembleArm64Debug`、四个模块的单元测试、lint、颜色成对校验脚本。文档里记录了某个基线的通过线：**51/51 单元测试、lint 0 error、33 个颜色全部成对定义**。`scripts/check-color-pairs.py` 会检查 light / night 两套 colors.xml 的名称集合与所有 `@color/` 引用，防止改主题时留下悬空颜色。

但文档也说得很清楚：CI 只跑构建、单测、颜色校验和上传 APK，lint / Release / 冷编译 / 真机手测仍要本地做；目前**没有 instrumentation 或 UI 自动化测试**，界面靠真机手测和截图判据。这份诚实比一个全绿的 badge 更有用。

## 已知限制与下一步

- `minSdk 36`，只支持 Android 16 及以上——为了少背历史包袱，代价是设备覆盖面小；
- 依赖百度地图 SDK（专有组件，需要自己的 AK）；
- 一个人的五个模块 + GL 自绘，维护成本不低，很多行为（如最近删除、动态照片）依赖系统版本和厂商实现；
- 验证报告里的截图体积不小（已从版本库排除），需要定期归档。

回到开头的问题：写一个自建相册值不值？如果只看“能不能显示图片”，肯定不值；但这几个月把 MediaStore、Provider、GL 纹理、XMP、端侧模型和隐私边界串成了一条完整的线，也学会了在“性能直觉”和“可访问性 / 可维护性”之间做取舍。接下来想继续打磨的是更稳定的真机回归和更多相册整理能力，而不是再加一个炫技的动画。
