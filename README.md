# Yubin 的博客

[![Deploy to GitHub Pages](https://github.com/yubin0813/yubin0813.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/yubin0813/yubin0813.github.io/actions/workflows/deploy.yml)

> 记录机器人、ROS 2、运动学、SLAM 与具身智能方向的学习和思考。

**在线访问：** <https://yubin0813.github.io> · **RSS：** <https://yubin0813.github.io/rss.xml>

## 功能

- 基于 Astro 的静态博客，加载快、SEO 友好
- 文章分类：`tech`（技术）/ `essay`（随笔）
- 支持草稿：`draft: true` 的文章不会发布
- 明暗主题切换，默认跟随系统
- 代码块使用 Shiki 双主题高亮
- RSS 订阅与 sitemap
- GitHub Actions 自动部署到 GitHub Pages

## 技术栈

| 部分 | 选型 |
| --- | --- |
| 框架 | [Astro](https://astro.build) 7 |
| 样式 | Tailwind CSS 4 |
| 内容 | Markdown（Astro 内容集合） |
| 集成 | `@astrojs/mdx`、`@astrojs/rss`、`@astrojs/sitemap` |
| 部署 | GitHub Actions + GitHub Pages |

## 本地运行

需要 Node.js 22 及以上版本（见 `package.json` 的 `engines`）。

```bash
npm ci
npm run dev       # 启动开发服务器，默认 http://localhost:4321
npm run build     # 构建静态站点到 dist/
npm run preview   # 本地预览构建结果
```

其他脚本见 `package.json`；`npm run check` 需要先安装 `@astrojs/check`。

## 写一篇文章

1. 在 `src/content/posts/` 下新建 Markdown 文件。文件名建议使用英文、数字和短横线（例如 `ros2-dds-note1.md`），避免中文文件名。
2. 在文件开头添加 frontmatter：

```yaml
---
title: '文章标题'
description: '一句话摘要，用于文章列表和 SEO'
pubDate: 2026-12-19
category: tech        # tech | essay
tags: ['ROS 2', '机器人']
draft: false          # true 时不发布
---
```

3. 正文使用 Markdown。图片放在 `src/content/posts/photo/`，在文章中通过相对路径引用：

```markdown
![图片说明](./photo/example.png)
```

4. 运行 `npm run dev` 预览，确认无误后提交并 push 到 `main`，GitHub Actions 会自动部署。

## 目录结构

```text
.
├── .github/workflows/deploy.yml   # GitHub Pages 自动部署
├── public/                        # 静态资源（favicon 等）
├── src/
│   ├── components/                # Header、Footer、PostCard、ThemeToggle
│   ├── content/posts/             # 文章（Markdown）
│   │   └── photo/                 # 文章图片
│   ├── layouts/                   # 页面布局
│   ├── pages/                     # 首页、分类页、文章页、RSS、404
│   ├── styles/global.css          # 全局样式
│   ├── content.config.ts          # 文章 frontmatter 定义与校验
│   └── site.config.ts             # 站点信息与社交链接
├── astro.config.mjs               # Astro 配置（sitemap、Shiki 主题等）
├── package.json
└── tsconfig.json
```

## 修改站点信息

- `src/site.config.ts`：站点地址、标题、描述、作者、默认主题、社交链接。
- `src/content.config.ts`：文章字段定义与校验规则。
- `astro.config.mjs`：站点地址、Markdown 高亮主题、sitemap、MDX、Tailwind。

## 部署

- 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。
- push 到 `main` 会触发 `.github/workflows/deploy.yml`：使用 Node 22、`npm ci`、Astro 构建，然后发布到 GitHub Pages。
- 也可以在 Actions 页面手动触发（`workflow_dispatch`）。

## 版权说明

除特别注明外，博客文章版权归作者所有，转载请注明出处与原文链接；文中引用的论文、图片、模型等版权归原作者。代码部分仅作参考。

## 联系

- GitHub：[@yubin0813](https://github.com/yubin0813)
- RSS：<https://yubin0813.github.io/rss.xml>
