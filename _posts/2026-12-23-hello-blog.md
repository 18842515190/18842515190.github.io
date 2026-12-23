---
layout: post
title: "博客上线了：GitHub Pages + Jekyll 搭建记录"
date: 2026-12-23 10:00:00 +0800
categories: 随笔
---

这是这个博客的第一篇文章，记录一下它是怎么搭起来的。

## 为什么选 GitHub Pages

- 免费托管，自带 HTTPS
- 用 Git 管理文章，写博客就像提交代码
- 原生支持 Jekyll，写 Markdown 就能生成页面

## 搭建步骤

1. 在 GitHub 创建一个名为 `18842515190.github.io` 的仓库
2. 在仓库的 Settings → Pages 里把发布来源设为 `main` 分支根目录
3. 用 Jekyll + minima 主题写页面，推送后自动构建

## 怎么发新文章

在 `_posts` 目录下新建文件，文件名格式为 `YYYY-MM-DD-英文标题.md`，开头写上：

```markdown
---
layout: post
title: "文章标题"
date: 2026-12-23 09:00:00 +0800
categories: 笔记
---
```

下面直接写正文就行。提交后等一两分钟，GitHub Pages 会自动重新构建，新文章就会出现在首页。

> 注意：`date` 不要写成未来的时间，否则 Jekyll 默认不会把文章发布出来。

## 接下来

- 坚持把学习笔记写下来
- 有空再折腾一下样式和域名