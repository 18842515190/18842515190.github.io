# 技术笔记

个人技术博客，基于 GitHub Pages + Jekyll（minima 主题）。

- 站点地址：https://18842515190.github.io
- 发布方式：`main` 分支根目录，由 GitHub Pages 自动构建

## 写新文章

在 `_posts/` 目录下新建 `YYYY-MM-DD-标题.md`，写好 front matter 后提交即可，一两分钟后自动更新。

```markdown
---
layout: post
title: "文章标题"
date: 2026-12-23 09:00:00 +0800
---

正文……
```

## 目录结构

- `_config.yml`：站点配置（标题、简介、主题等）
- `index.md`：首页
- `about.md`：「关于」页面
- `archive.md`：归档页（按年份列出全部文章）
- `_posts/`：博客文章