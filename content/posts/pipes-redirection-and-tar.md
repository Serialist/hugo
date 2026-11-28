---
title: "Linux 管道、重定向与归档压缩常用命令"
date: 2026-11-26T16:00:00+08:00
draft: false
categories: ["系统管理"]
tags: ["Linux", "管道", "重定向", "tar", "grep"]
summary: "介绍 Linux 标准输入/输出/错误流、重定向符、管道符 | 的组合用法，以及 tar 打包压缩与 df/du 磁盘查看命令。"
---

## 一、标准流与重定向

Linux 进程默认打开三个标准流，对应文件描述符如下：

- `0`：**标准输入（stdin）**，默认来自键盘
- `1`：**标准输出（stdout）**，默认输出到终端屏幕
- `2`：**标准错误（stderr）**，默认输出到终端屏幕

常见重定向操作符：
- `>`：覆盖重定向标准输出到文件
- `>>`：追加重定向标准输出到文件
- `2>/dev/null`：将错误输出丢弃到黑洞设备（常用于屏蔽 `find` 无权限报错）

```bash
# 将 /tmp 目录列表写入 ~/a.txt 并查看
ls /tmp > ~/a.txt
cat ~/a.txt

# 全局查找 passwd 文件并屏蔽权限错误
find / -name passwd 2>/dev/null
```

## 二、管道符 `|` 的威力

管道符 `|` 用于将前一个命令的标准输出作为后一个命令的标准输入，实现命令组合：

```bash
# 统计 /etc/passwd 中包含 bin 的行数
cat /etc/passwd | grep bin | wc -l

# 查看系统物理 CPU 个数
grep 'physical id' /proc/cpuinfo | sort -u | wc -l
```

## 三、归档压缩与磁盘空间查看

在系统日常维护中，常使用 `tar` 进行文件归档与压缩，使用 `df` 和 `du` 检查磁盘空间：

```bash
# 使用 tar 打包 /etc 目录并解压到桌面
tar -czvf ~/etc_backup.tar.gz /etc
tar -xzvf ~/etc_backup.tar.gz -C ~/Desktop

# 查看文件系统磁盘占用情况（人类可读格式）
df -h

# 查看 /bin 目录总大小
du -sh /bin/

# 查看当前内存使用情况
free -h
```
