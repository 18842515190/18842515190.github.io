---
layout: post
title: "Windows PowerShell 常用命令速查"
date: 2026-12-20 19:30:00 +0800
---

在 Windows 上折腾，PowerShell 是绕不开的。这里记一些常用的命令。

## 文件和目录

```powershell
Get-ChildItem                                # 列出当前目录（相当于 ls / dir）
Set-Location C:\Users                        # 切换目录（cd）
New-Item -ItemType Directory -Name 新建文件夹  # 新建文件夹
Copy-Item a.txt b.txt                        # 复制文件
Move-Item a.txt C:\tmp                       # 移动文件
Remove-Item a.txt                            # 删除文件
```

## 看文件内容

```powershell
Get-Content README.md          # 读取文本（相当于 cat）
Get-Content log.txt -Tail 20   # 看最后 20 行
```

## 查找和过滤

```powershell
Select-String -Path *.md -Pattern "关键词"   # 在文件里搜索
Get-ChildItem -Recurse -Filter *.png         # 递归查找 png 文件
```

## 其他常用

```powershell
Get-Date                  # 当前时间
Get-Process               # 进程列表
Get-Help Get-Content      # 看命令的帮助
```

## 小提示

- 命令和参数不区分大小写
- 用 `|` 可以把上一步的输出交给下一步，比如 `Get-Process | Where-Object CPU -gt 100`
- 记不住参数时，`Get-Help 命令 -Examples` 看例子最快