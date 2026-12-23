---
layout: post
title: "Jekyll 博客写作与自定义指南"
date: 2026-12-21 21:00:00 +0800
---

这个博客用 Jekyll + minima 主题，这篇记录一下日常写作和改站点的常用操作。

## 目录结构

| 文件 | 作用 |
| --- | --- |
| `_config.yml` | 站点名称、简介、导航等全局配置 |
| `index.md` | 首页 |
| `about.md` | 关于页 |
| `archive.md` | 归档页 |
| `_posts/` | 所有文章 |
| `README.md` | 仓库说明 |

## 新建一篇文章

在 `_posts` 里新建 `YYYY-MM-DD-英文标题.md`，开头写上 front matter：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-21 20:00:00 +0800
---
```

文件名里的日期和 front matter 里的日期最好保持一致；`date` 不能是未来的时间，否则文章不会被生成。

## 改站点信息

打开 `_config.yml`：

```yaml
title: 技术笔记
description: 记录学习过程中的笔记与折腾
```

改完提交，等一两分钟自动生效。

## 加一个导航页面

1. 在根目录新建 `xxx.md`，front matter 里写 `layout: page`
2. 把它加到 `_config.yml` 的 `header_pages` 列表里

## 主题能改什么

minima 支持在 `_config.yml` 里设置日期格式，比如：

```yaml
minima:
  date_format: "%Y年%m月%d日"
```

想改颜色、字体这些样式的话，可以在 `assets/main.scss` 里覆盖主题样式，有空再折腾。