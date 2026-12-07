---
tags:
  - 操作系统
  - 计算机基础
  - Core-Dumped
source: https://www.youtube.com/playlist?list=PL9vTTBa7QaQPdvEuMTqS9McY-ieaweU8M
---

# Core Dumped 操作系统系列

> 官方播放列表《Operating Systems Theory》的逐集中文学习笔记。每章按视频讲解顺序整理，保留主要论证、案例、技术细节和适用范围。内容依据 YouTube 自动字幕改写，字幕可能存在转写误差；赞助及订阅口播已略去。

## 系列概念路线

1. 从程序和进程的区别开始，理解进程上下文、PCB 与上下文切换。
2. 了解用户态、内核态、系统调用、中断和定时器如何共同控制 CPU 与设备。
3. 理解进程间通信，以及线程如何支持单进程内的多个执行流。
4. 比较并发与并行，学习 CPU 调度、竞态条件和共享数据同步问题。
5. 通过 ABI、硬件上下文保存和内存边界检查理解系统兼容性与隔离。

## 逐集笔记

- [第 01 集：程序与进程](01%20-%20%E7%A8%8B%E5%BA%8F%E4%B8%8E%E8%BF%9B%E7%A8%8B.md) — A PROGRAM is not a PROCESS.
- [第 02 集：进程上下文与 PCB](02%20-%20%E8%BF%9B%E7%A8%8B%E4%B8%8A%E4%B8%8B%E6%96%87%E4%B8%8E%20PCB.md) — The Most Successful Idea in Computer Science
- [第 03 集：用户态、内核态与系统调用](03%20-%20%E7%94%A8%E6%88%B7%E6%80%81%E3%80%81%E5%86%85%E6%A0%B8%E6%80%81%E4%B8%8E%E7%B3%BB%E7%BB%9F%E8%B0%83%E7%94%A8.md) — How a Single Bit Inside Your Processor Shields Your Operating System's Integrity
- [第 04 集：进程间通信：共享内存与消息传递](04%20-%20%E8%BF%9B%E7%A8%8B%E9%97%B4%E9%80%9A%E4%BF%A1%EF%BC%9A%E5%85%B1%E4%BA%AB%E5%86%85%E5%AD%98%E4%B8%8E%E6%B6%88%E6%81%AF%E4%BC%A0%E9%80%92.md) — IPC: To Share Memory Or To Send Messages
- [第 05 集：单核处理器上的线程](05%20-%20%E5%8D%95%E6%A0%B8%E5%A4%84%E7%90%86%E5%99%A8%E4%B8%8A%E7%9A%84%E7%BA%BF%E7%A8%8B.md) — Why Are Threads Needed On Single Core Processors
- [第 06 集：多核系统上的线程与并行](06%20-%20%E5%A4%9A%E6%A0%B8%E7%B3%BB%E7%BB%9F%E4%B8%8A%E7%9A%84%E7%BA%BF%E7%A8%8B%E4%B8%8E%E5%B9%B6%E8%A1%8C.md) — Threads On Multicore Systems
- [第 07 集：应用程序为何依赖操作系统](07%20-%20%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F%E4%B8%BA%E4%BD%95%E4%BE%9D%E8%B5%96%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F.md) — Why Applications Are Operating-System Specific
- [第 08 集：多任务切换中的硬件支持](08%20-%20%E5%A4%9A%E4%BB%BB%E5%8A%A1%E5%88%87%E6%8D%A2%E4%B8%AD%E7%9A%84%E7%A1%AC%E4%BB%B6%E6%94%AF%E6%8C%81.md) — How Hardware Assist Software When Multitasking
- [第 09 集：CPU 调度算法](09%20-%20CPU%20%E8%B0%83%E5%BA%A6%E7%AE%97%E6%B3%95.md) — The Fancy Algorithms That Make Your Computer Feel Smoother
- [第 10 集：竞态条件](10%20-%20%E7%AB%9E%E6%80%81%E6%9D%A1%E4%BB%B6.md) — The Weirdest Bug in Programming - Race Conditions
- [第 11 集：进程间内存隔离](11%20-%20%E8%BF%9B%E7%A8%8B%E9%97%B4%E5%86%85%E5%AD%98%E9%9A%94%E7%A6%BB.md) — Why Can't Programs Access Each Other's Memory?

## 术语索引

| 术语 | 含义 |
| --- | --- |
| Process，进程 | 运行中的程序及其执行上下文、资源和状态。 |
| Thread，线程 | 进程内独立调度的执行流，有自己的程序计数器、寄存器状态和栈。 |
| PCB，进程控制块 | 操作系统记录进程状态、CPU 状态、内存和资源信息的数据结构。 |
| Context switch，上下文切换 | 保存当前任务状态并恢复另一个任务状态的过程。 |
| User mode / Kernel mode | 用户态限制特权操作；内核态允许操作系统执行受保护指令。 |
| System call，系统调用 | 用户程序请求操作系统提供受保护服务的接口。 |
| IPC，进程间通信 | 不同进程交换数据的机制，常见模型有共享内存和消息传递。 |
| CPU burst / I/O burst | 连续执行 CPU 指令的阶段 / 等待 I/O 或事件的阶段。 |
| Concurrency / Parallelism | 多任务交替推进 / 多任务在不同执行核心上同时运行。 |
| Race condition，竞态条件 | 结果取决于并发执行流访问共享资源的时序和顺序。 |
| ABI，应用二进制接口 | 规定二进制程序在特定操作系统和架构下如何传递调用和数据。 |
| Dispatch latency，分派延迟 | 分派器停止一个任务并启动另一个任务所需的时间。 |
| Starvation，饥饿 | 调度策略使任务长期得不到 CPU 或其他资源。 |

## 复习问题

1. 同一个可执行程序为什么能对应多个不同进程？解释器和源文件分别处于什么角色？
2. 为什么上下文切换不能只保存程序计数器？进程的哪些资源也属于执行上下文？
3. 用户态怎样通过系统调用使用硬件？定时器中断又如何实现抢占？
4. 共享内存和消息传递各自把哪些职责交给应用或操作系统？
5. 线程与进程分别共享和独占哪些状态？线程为什么各自需要栈？
6. 并发与并行有什么区别？数据并行与任务并行的拆分方式分别是什么？
7. 相同 CPU 架构为何仍不能保证跨操作系统运行？ABI 与可执行文件格式分别规定什么？
8. 中断到来时，CPU 为什么需要硬件帮助保存状态？视频介绍了哪些硬件方案？
9. FCFS 的 convoy effect 如何发生？SJF 为什么能降低平均等待时间，又为何难以完美实现？
10. 时间片过长和过短分别有什么代价？响应时间与周转时间有什么区别？
11. 优先级调度为何会饥饿？老化和多级反馈队列分别如何缓解？
12. 为什么普通变量的读—改—写可能丢更新？共享标志变量为何也可能产生竞态？
13. 基址和界限寄存器怎样限制访存？操作系统在上下文切换中需要更新什么？
