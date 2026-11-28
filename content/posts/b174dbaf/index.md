---
title: "STM32 芯片锁死的解决"
date: 2026-05-10T10:00:00+08:00
lastmod: 2026-05-10T10:00:00+08:00
draft: false
categories: ["嵌入式"]
tags: ["嵌入式"]
---
# STM32 芯片锁死的解决

## 原因

1. 没设置烧录方式，导致sw烧录口无法用

	![image-20260510234653033](image-20260510234653033.png)

## 串口烧录法

可解决没设debug为sw造成的问题。

1. 下载 FlyMcu

2. 将 BOOT 0 引脚接高电平

3. 编译二进制 hex 源文件

	![e05109f35abcce25cda9f4b378913b4e](e05109f35abcce25cda9f4b378913b4e.jpg)

4. 在 flymcu 中选择 hex文件

	![2](2-1778424253287-6.jpg)

	![3](3.jpg)

5. 把 stm32 的串口用 TTL 转 USB 模块连接电脑

6. 设置 flymcu

	![4](4.jpg)

7. 用 flymcu 烧录

8. 将 boot0 接地 然后正常烧录