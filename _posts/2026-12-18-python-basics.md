---
layout: post
title: "Python 基础语法速查（入门版）"
date: 2026-12-18 21:00:00 +0800
---

把 Python 入门阶段最常用的语法放在一篇里，忘了就回来翻。

## 变量和类型

```python
name = "小明"      # 字符串
age = 18           # 整数
height = 1.75      # 浮点数
is_student = True  # 布尔值
```

## 条件判断

```python
if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

## 循环

```python
for i in range(5):
    print(i)

while n > 0:
    n -= 1
```

## 列表和字典

```python
fruits = ["苹果", "香蕉", "橙子"]
fruits.append("葡萄")
print(fruits[0])

scores = {"语文": 90, "数学": 95}
print(scores["数学"])
```

## 函数

```python
def add(a, b):
    return a + b

print(add(1, 2))
```

## 常用小技巧

- `len()`：长度
- `str()`、`int()`：类型转换
- `f"你好，{name}"`：f-string 格式化
- 列表推导式：`[x * 2 for x in range(5)]`
- 读文件：`with open("a.txt", encoding="utf-8") as f: print(f.read())`