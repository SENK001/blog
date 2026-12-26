# Senk 的博客

个人技术博客的源文件：Hexo 7 + ShokaX 主题，记录 Android、C++、Qt、系统编程等项目实践。

- 线上地址：<https://senk001.github.io>
- 生成的站点仓库：<https://github.com/SENK001/SENK001.github.io>
- 项目索引：<https://senk001.github.io/projects/>

## 本地开发

需要 Node.js ≥ 20 与 pnpm。

```bash
pnpm install
pnpm exec hexo clean
pnpm exec hexo generate     # 输出到 public/
pnpm exec hexo server       # 本地预览 http://localhost:4000
```

## 写文章

文章在 `source/_posts/`，文件名用英文 slug，决定 URL（`/年/月/日/slug/`）。示例 front matter：

```yaml
---
title: 文章标题
date: 2026-12-27 12:00:00
tags: [Android, Kotlin]
categories: [Android]
description: 列表页与摘要里显示的一句话。
cover: images/covers/gallery.jpg
sticky: true          # 可选，置顶
---
```

常用资源：

- 封面图：`source/images/covers/`（1200×630 JPG；没有 `cover` 时会回退到随机外链图）
- 正文配图：`source/images/posts/`
- 独立页面：`source/projects/index.md`、`source/about/index.md`、`source/friends/index.md`
- 菜单：`_config.shokax.yml` 的 `menu`；新增菜单项的翻译在 `source/_data/languages.yml`

## 发布

`_config.yml` 里 `deploy` 指向 `https://github.com/SENK001/SENK001.github.io.git` 的 `main` 分支（GitHub Pages legacy 构建）。

```bash
pnpm exec hexo clean
pnpm exec hexo generate
pnpm exec hexo deploy      # 把 public/ 提交并强制推送到 Pages 仓库 main
```

本机使用 GitHub CLI 作为 git 凭据助手（`gh auth setup-git`）。部署后可以用下面的命令确认 Pages 构建：

```bash
gh api repos/SENK001/SENK001.github.io/pages/builds/latest --jq '{status,commit,updated_at}'
```

## 目录

```
_config.yml             Hexo 配置（站点 / URL / 部署 / feed / markdown）
_config.shokax.yml      主题配置（菜单、社交链接、首页、字体等）
source/_posts/          文章 Markdown
source/projects/        项目页
source/about/           关于页
source/images/          封面与正文配图
source/_data/           avatar、随机图列表、语言补充
scripts/                保留给以后的自定义脚本
themes/shokax -> node_modules/hexo-theme-shokax（由 pnpm 安装生成）
```
