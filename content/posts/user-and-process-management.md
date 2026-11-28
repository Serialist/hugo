---
title: "Linux 用户管理与进程控制笔记"
date: 2026-11-28T09:00:00+08:00
draft: false
categories: ["系统管理"]
tags: ["Linux", "用户管理", "进程管理", "ps", "kill"]
summary: "梳理 Linux 用户切换与创建命令（su、useradd）、进程状态查看（ps、top）以及使用 kill/pkill 发送信号终止进程的常用操作。"
---

## 一、Linux 用户与权限切换

在多用户系统中，超级用户（`root`，UID 为 `0`，主目录为 `/root`）拥有最高权限。普通用户可通过以下方式进行用户管理与身份切换：

- `su - username`：切换用户身份并加载目标用户的环境变量
- `sudo command`：以超级用户权限执行单条命令
- `useradd -m newuser`：创建新用户并自动生成其主目录
- `passwd newuser`：为新用户设置或修改密码
- `whoami` / `id`：查看当前登录用户及 UID/GID 信息

## 二、进程状态查看与信号终止

**进程**是程序在内存中的一次动态执行过程。常见进程状态包括运行态（R）、可中断睡眠态（S）、不可中断睡眠态（D）、停止态（T）与僵尸态（Z）。

### 常用监控与查找命令

```bash
# 实时查看系统负载与进程资源占用
top

# 查看所有进程详细信息并过滤关键字
ps -aux | grep yes
```

### 终止进程

获取到进程的 PID 后，可使用 `kill` 命令向进程发送信号：
- `kill -15 PID`（SIGTERM）：正常请求进程优雅退出（默认信号）
- `kill -9 PID`（SIGKILL）：强制立即杀死进程

如果需要批量终止同名进程，可以使用 `pkill` 或 `killall`：

```bash
# 批量杀死所有名为 yes 的进程
pkill -9 yes
# 或
killall -9 yes
```
