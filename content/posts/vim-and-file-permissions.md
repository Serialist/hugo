---
title: "Vim 编辑器与 Linux 文件权限管理实践"
date: 2026-11-23T14:30:00+08:00
draft: false
categories: ["Linux基础"]
tags: ["Linux", "Vim", "文件权限", "chmod"]
summary: "总结 Vim 编辑器的三种核心工作模式，以及使用 ls -l、chmod、chown 等命令进行文件属性与权限管理的实验记录。"
---

## 一、Vim 编辑器的三种工作模式

`vim` 是 Linux 下最常用的全屏幕纯文本编辑器，主要包含三种模式：

1. **命令模式（Normal Mode）**：打开 `vim` 后的默认模式，支持光标移动（`h/j/k/l`）、复制（`yy`）、粘贴（`p`）、删除（`dd`）等操作。
2. **插入模式（Insert Mode）**：在命令模式下按 `i`、`a` 或 `o` 进入，用于正常输入文本；按 `Esc` 返回命令模式。
3. **末行模式（Command-line Mode）**：在命令模式下输入 `:` 进入，可执行保存（`:w`）、退出（`:q`）、保存并退出（`:wq`）、强制退出（`:q!`）以及查找替换等命令。

## 二、文件权限查看与修改实践

在 Linux 中，使用 `ls -l` 可以查看文件的详细属性。权限字段共有 10 个字符，第 1 位表示文件类型，后 9 位每 3 位一组，分别对应**属主（u）**、**属组（g）**和**其他用户（o）**的**读（r=4）、写（w=2）、执行（x=1）**权限。

### 实验示例：创建脚本并赋予执行权限

```bash
# 1. 创建实验目录并新建脚本文件
mkdir -p ~/testchd
cd ~/testchd
vim a.txt
```

在 `a.txt` 中写入以下内容并保存：

```bash
#!/bin/bash
echo "I love Linux"
```

查看初始权限并添加属主执行权限：

```bash
ls -l a.txt
# 输出示例：-rw-rw-r-- 1 user user 32 Nov 23 14:30 a.txt

chmod u+x a.txt
ls -l a.txt
# 输出示例：-rwxrw-r-- 1 user user 32 Nov 23 14:30 a.txt

# 执行脚本
./a.txt
```

### 权限限制验证

如果使用 `chmod u-r a.txt` 去掉属主的读权限，再用 `vim a.txt` 打开时，Vim 会提示 `Permission denied`（只读或无法读取内容），这直观验证了 Linux 权限控制机制的有效性。

此外，更改文件所有者和所属组可使用 `chown user:group filename` 命令。
