---
title: 给 Android 数据库做一把“只读手术刀”：AndroidDatabaseViewer
date: 2026-12-27 00:45:00
tags: [Qt, SQLite, adb, C++]
categories: [工具]
description: 用 Qt 6 写一个 Windows 桌面工具：通过 adb 把可调试应用的 SQLite 数据库拉成快照，恢复 WAL 后以只读方式查看结构、数据、执行 SQL 和可视化查询。
cover: images/covers/android-database-viewer.jpg
---

> 项目地址：[SENK001/AndroidDatabaseViewer](https://github.com/SENK001/AndroidDatabaseViewer) · 发布：[v0.1.0](https://github.com/SENK001/AndroidDatabaseViewer/releases/tag/v0.1.0)

调试 Android 应用时，想看一眼应用数据库里的表结构和数据，通常得先 `adb shell`、`run-as`、`ls`、`cat` 或 `exec-out` 把文件拉出来，再找别的工具打开。麻烦不说，如果应用正在写库，直接拷出来的主库还可能和 WAL 对不上。

今年 7 月我先用 JavaFX 写过一个 **SQLiteViewer**：能打开本地 `.db`，看表、翻数据、写 SQL，后来打到了 v1.1.1。但它解决的是“本地文件”这一步，和“从手机上的可调试应用拿库”之间还断着。12 月我索性用 Qt 6 把两头接起来，做了 **AndroidDatabaseViewer**，12 月 26 日发布 v0.1.0 便携版。

## 一次完整的打开流程

```
双击应用
  → adb 列出设备 / 可调试应用
  → adb run-as <pkg> ls databases
  → adb exec-out 拉取主库 + -wal / -shm / -journal
  → 本地恢复（WAL checkpoint / journal 处理）
  → 只读连接打开快照
  → 左侧对象树：表 / 视图 / 索引 / 触发器
  → 右侧四个标签页
```

界面分成左右两栏：左边按“设备 → 应用 → 数据库文件 → 表/视图/索引/触发器”组织成树；双击一个可调试应用会在自己的标签页里打开，重复打开同一个设备 / 应用会激活已有标签页。每个数据库文件旁边会标注是否存在 WAL。

## 四个标签页

1. **数据结构**：数据库概览（大小、page size、page count、freelist、编码、journal mode、user_version、application_id、对象数量）；表和视图的 DDL、列（类型、非空、默认值、主键、隐藏列）、索引、外键、触发器；还能一键执行 `PRAGMA integrity_check`，DDL 可复制。
2. **数据**：分页浏览（默认 200 行/页），点表头排序，行号跨页连续；大表会异步统计总行数，超时降级成“未知”；单元格查看器可切换文本 / 十六进制、复制选中区域、导出当前页 CSV；“筛选…”直接跳到图形查询。
3. **查询（SQL）**：带行号和关键字高亮的 SQL 编辑器，支持多语句（按 `sqlite3_prepare` 的 tail 逐条执行）、执行选中或全部、错误位置高亮、停止 / 超时取消、最近 30 条历史、打开 / 保存 `.sql`，结果可导出 CSV。
4. **查询（图形）**：单表 / 视图上选列、聚合（COUNT / SUM / AVG / MIN / MAX、COUNT DISTINCT）、DISTINCT、WHERE 条件（比较、LIKE、BETWEEN、IS NULL）、GROUP BY、ORDER BY、LIMIT；值用参数绑定，实时预览生成的 SQL，可以把结果再发回 SQL 编辑器。v1 只支持单表，JOIN 还得回 SQL 标签页。

## “只读”不是写在 README 里就完了

这个工具动的是别人的数据库，所以“不修改设备上的数据”必须落在实现上：

- 设备侧只执行列目录和读文件，不写任何东西；
- 拉下来的是**本地快照**；只有在恢复快照副本的 WAL / journal 阶段，才会以读写方式打开这个本地副本做 checkpoint，之后删除 sidecar 文件；
- 真正查询时用 `sqlite3_open_v2(..., SQLITE_OPEN_READONLY)`；
- 同时打开 `PRAGMA query_only=ON` 和 `SQLITE_DBCONFIG_DEFENSIVE`，并禁用扩展加载；
- 通过 `run-as` 只能访问可调试应用的标准 `/data/data/<pkg>/databases`，不支持 root 或 SQLCipher —— 这是刻意的范围限制。

换句话说，就算用户在 SQL 编辑器里误敲了 `DELETE` 或 `DROP TABLE`，最终也只会被只读连接拒绝；设备上的库从头到尾没有被写回。

## 技术选型：Qt 6 + MSVC + CMake + vcpkg

桌面端用的是 Qt 6 Widgets（验证版本 6.11.1）、SQLite3 和 MSVC（v143）。没有用 Electron 或 Python 打包，是因为想要一个启动快、单目录拷走就能运行的原生小工具：

- CMake 3.25+，配合 `CMakePresets.json` 的 `vs2022-x64` / `release` / `debug`；
- vcpkg 用 classic 模式安装 `qtbase`、`sqlite3`，避免在项目里重新构建一遍 Qt；
- `scripts/build.ps1`、`run.ps1` 负责注入 Qt 插件和 vcpkg 的 DLL 路径；
- 发布时把 Qt 运行库、插件和 MSVC 运行库一起打进便携包，解压后直接运行。

也支持 `--open <file.db>` 打开本地 SQLite 文件，不连手机也能拿来当普通的只读查看器用。

## 测试：没有真机也能把链路跑通

QtTest 套件分成六个可执行文件：adb 输出解析、SQLite/查询、图形 SQL 生成、通用工具、无设备 UI 冒烟，以及一个用 **mock adb** 跑完整工作区的端到端测试。

`mock_adb` 模拟 `devices` → `dumpsys package` → `run-as ls` → `exec-out cat` 的返回，验证从“发现应用”到“快照恢复 → 工作区数据表”的整条链路，并严格校验设备侧命令的引号形式。`tools/make_sample_db.py` 会生成一个刁钻的示例库：表、视图、索引、触发器、`WITHOUT ROWID` / `STRICT` 表、生成列、保留字标识符、NULL / BLOB / 长文本、240 行分页数据，专门用来撞边界。

不过 v0.1.0 的 CHANGELOG 里我也写明了：**当前环境没有连接 Android 真机**，`run-as` 和不同 OEM 的真实行为还需要有设备时人工验收；adb 命令构造与整个工作区由 mock 覆盖，不能替代真机。这一步没验过就不会写“已验证”。

## 已知的限制

- 只读：不支持编辑数据、DDL 或写回设备；
- 只支持标准 `/data/data/<pkg>/databases`，不处理 root、SQLCipher、外置存储数据库；
- 图形查询 v1 仅单表；
- 自带的 SQLite 构建没有 FTS3/4/5 和 RTREE 模块；
- 仅 Windows 10/11 x64。

从 7 月的 JavaFX 本地查看器，到 12 月的 Qt 6 Android 调试工具，中间补上的不只是界面，而是“拉取—恢复—只读—验证”这条责任链。下一步想做的事很具体：找几台不同厂商的真机把 `run-as` 行为跑一遍，然后补上对视图 / 虚拟表的只读测试和更细的错误提示。
