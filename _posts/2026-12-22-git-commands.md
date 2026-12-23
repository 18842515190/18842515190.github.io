---
layout: post
title: "Git 常用命令速查"
date: 2026-12-22 20:00:00 +0800
---

平时写代码绕不开 Git，把常用的命令整理在这里，方便随时翻。

## 配置（只需一次）

```bash
git config --global user.name "你的名字"
git config --global user.email "you@example.com"
```

## 从头开始

```bash
git init                  # 初始化一个仓库
git clone <仓库地址>       # 克隆别人的仓库
```

## 日常三件套

```bash
git status                # 看当前状态
git add .                 # 把所有改动加入暂存区
git commit -m "说明"      # 提交
```

## 分支

```bash
git branch                # 查看分支
git switch -c dev         # 新建并切换到 dev 分支
git switch main           # 切回 main 分支
git merge dev             # 把 dev 合并进当前分支
```

## 远程仓库

```bash
git remote -v             # 查看远程地址
git pull                  # 拉取最新代码
git push                  # 推送本地提交
```

## 查看历史

```bash
git log --oneline         # 简洁的提交历史
git diff                  # 查看未提交的改动
```

## 后悔药

```bash
git restore <文件>         # 撤销工作区的修改
git reset --soft HEAD~1   # 撤销上一次提交，保留修改
```

> 提醒：`reset` 和 `push --force` 这类命令会改写历史，用之前先确认清楚。