# Infra Knowledge Base

A personal, public learning knowledge base about software systems, Linux, backend engineering, containers, Kubernetes, networking, storage, and virtualization.

## Learning philosophy

The goal is not only to understand technologies, but to develop the ability to analyze problems independently, solve them, and deliver engineering outcomes. See [From Technical Understanding to Engineering Capability](./技术成长方法论.md).

## Start here

- [Learning map](./06-软件技术基础认识/README.md)
- [Five system lines](./06-软件技术基础认识/README.md)
- [Technical understanding method](./技术认知方法论.md)
- [Linux and kernel fundamentals](./01-底层与Linux内核/)
- [System deep dives](./07-系统专题/)
- [Backend foundations](./08-后端资料/README.md)
- [Skill: knowledge-diagram（技术知识可视化规范）](./.agents/skills/knowledge-diagram/SKILL.md)

## Scope and provenance

This repository contains general-purpose explanations and learning materials. Company-specific operational records, internal topology, credentials, customer/tenant identifiers, private logs, and raw work-session notes are intentionally excluded. Examples are generalized for education.

## Contributions and corrections

Prefer explanations that establish context, motivation, design, implementation, trade-offs, and boundaries. Distinguish verified facts from hypotheses and cite primary documentation for version-sensitive behavior.

---

# 从技术认知到工程能力：个人技术成长方法论

> 核心目标：不只是理解技术，而是逐渐具备利用技术独立分析问题、解决问题和完成工程交付的能力。

## 一、当前面临的问题

在过去的学习过程中，逐渐建立了不少技术认识：Linux 的进程、线程、系统调用和内存管理；容器的 Namespace、Cgroup、Capability；虚拟化的 KVM、VMM、virtio、MicroVM；沙箱的模板、快照、存储映射；Kubernetes 的控制器、调度和资源管理；以及 Agent、执行环境和沙箱管理。

这些知识之间已经开始形成联系，也逐渐能够从整体框架理解新的技术问题。但存在一个问题：**理解了很多技术原理，却不清楚这些认识如何真正转化为自己的技术能力。**

容易形成这样的学习循环：发现问题 → 提出疑问 → 理解底层机制 → 建立整体框架 → 产生新的认识 → 继续研究下一个问题。这个过程有价值，但缺少关键的一环：**把技术认识转化为实际的工程能力。**

## 二、技术成长的五个层次

技术成长不等于知道更多技术名词，也不等于能够解释更多技术原理。可以将技术能力分为五个层次：

1. **知识认知**：知道某项技术是什么，主要解决什么问题。例如知道 Namespace 可以实现资源隔离。
2. **机制理解**：知道技术为什么能够解决问题，底层如何运作。例如理解 Mount Namespace 如何构建独立的挂载视图。
3. **问题分析**：面对实际问题，能够根据现象推导原因。例如从 PATH、挂载、权限、动态库等角度排查进程无法访问程序的问题。
4. **工程实践**：能够独立修改代码、设计方案、完成实验，并验证自己的判断。例如实现一套受限进程启动机制。
5. **工程设计**：面对复杂需求，能够选择技术方案，分析成本、风险、性能，并对最终结果负责。例如设计高并发、低启动延迟的云端沙箱系统。

**知识理解是技术成长的基础，但不能把知识理解本身当成技术成长的全部。** 真正需要逐渐加强的是后三个层次。

## 三、从技术认识到工程能力的转化循环

### ① 建立问题框架

先明确问题属于哪个技术领域，涉及哪些机制。例如沙箱无法访问某个目录，首先需要理解进程、文件系统和权限之间的关系。

### ② 提出可以验证的假设

不要停留在理解原理，而是提出具体判断。例如：进程无法访问该目录，可能是 Mount Namespace 中没有对应挂载，或者挂载是只读的。

### ③ 动手实验或阅读源码

通过实验、源码和运行数据验证判断。例如使用 bubblewrap（`bwrap`）创建不同的挂载视图，观察进程能否访问目标目录。

### ④ 解决实际工程问题

将认识应用到真实开发任务中。例如实现目录访问限制、进程超时终止和资源回收。

### ⑤ 沉淀可复用的工程经验

记录问题、解决方法、验证过程和适用边界，形成以后遇到类似问题时能够复用的分析方法。

这五个环节构成一个循环，不要求每次学习都完整走完，但需要避免长期停留在前两个环节。

## 四、结合当前技术方向的实践路径

不需要额外建立很多新的学习主线。Linux、容器、虚拟化、Kubernetes 和沙箱方向已经足够支撑持续成长。

### 方向 A：Linux 进程与隔离

目标：从理解 Linux 机制，走向能够独立实现基础的进程隔离功能。

实践项目：Mini Sandbox。

| 阶段 | 实际任务 | 能力提升 |
|---|---|---|
| 1 | 启动子进程 | 进程管理 |
| 2 | 设置工作目录和环境变量 | 进程执行控制 |
| 3 | Mount Namespace | 资源隔离 |
| 4 | Bind Mount | 文件系统管理 |
| 5 | Seccomp | 安全机制 |
| 6 | Cgroup | 资源控制 |
| 7 | 超时、回收、日志 | 工程完整性 |

最终目标：能够独立实现一个具备基础权限限制和资源控制能力的进程执行环境。

### 方向 B：沙箱存储与 IO

目标：从理解存储映射，走向具备实际的性能分析和优化能力。

实践过程：梳理 Guest 文件写入路径；找出 Host 侧对应 IO 路径；观察磁盘、Page Cache、块设备等指标；模拟多个沙箱并发 IO；找出性能瓶颈；修改参数或实现优化；对比优化前后的数据。

最终产出：一套 IO 观测方法、一份性能分析报告、一次可重复的压力实验，以及一项经过数据验证的优化。

### 方向 C：Kubernetes 沙箱管理

目标：从理解 Kubernetes 工作负载管理机制，走向具备系统设计能力。

以“多个 Agent 同时申请执行环境”为例，分析预热池、空闲实例数量、重复领取、创建失败、实例回收和用户资源配额。通过这些问题训练 Controller 设计、状态机设计、并发控制、资源调度和故障处理。

## 五、重新建立技术成长评价标准

| 评价维度 | 判断标准 |
|---|---|
| 理解能力 | 能否独立解释技术机制？ |
| 分析能力 | 能否从现象推导原因？ |
| 实现能力 | 能否独立完成一个功能？ |
| 调试能力 | 能否定位真实故障？ |
| 设计能力 | 能否权衡多个技术方案？ |
| 交付能力 | 能否形成可验证的工程结果？ |

尤其关注后三项。AI Agent 可以帮助写代码、查资料、分析日志，甚至协助完成实验，但自己必须逐渐形成独立判断能力：问题应该如何拆解？为什么选择这个技术方案？实验结果是否可信？优化到底有没有效果？代码进入生产环境会有什么风险？这些才是长期积累的技术资产。

## 六、今后的学习原则

每研究一个新问题，都尝试回答三个问题：

1. **这个问题在整体技术框架中处于什么位置？** 明确问题的上下游关系，避免孤立地学习技术。
2. **我需要掌握什么机制，才能独立分析它？** 找到真正需要深入的底层知识，而不是无边界地扩展学习范围。
3. **我能做什么实验、实现或者工程交付，证明自己真正掌握了它？** 尽量将学习落到可验证的结果上。

## 七、最终目标

不要把自己培养成一个能够把所有技术讲明白的人，而要把自己培养成一个能够利用技术解决复杂问题的人。

当前技术方向可以形成一条连贯路线：Go → Linux → 容器 → Kubernetes → KVM / MicroVM → 存储与 IO → 沙箱基础设施。

接下来需要逐渐从“理解技术”转向“使用技术解决问题”。

**理解技术是起点，解决问题是过程，形成独立的工程能力才是成长的目标。**
