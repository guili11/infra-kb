# Kubernetes 基础概念与运行逻辑：官方文档导读

核对日期：2026-12-15。面向做过部署和排障、希望重新建立概念体系的读者。

**以官方文档为正文，以本文为阅读路线。** 本文中的“导读”是整理者的解释，并非官方原话；引用用引文块标出，其余采用概括。官方定义、语义和具体字段以链接原文及实际集群版本为准。部分中文页面提示更新滞后，遇到疑义可切换同页 English，并选择集群对应的文档版本。

## 怎么读

第一遍只读第 1～5 节：理解对象、控制器、Pod、组件和 Service。每节先读导读，再打开官方原文指定部分。暂时跳过长 YAML、高级选项和完整字段表。

第二遍读第 6～8 节，把稳定运行、完整链路和自己的实际案例接起来。无需先安装集群。

每节只检验一件事：能否解释这个概念解决的问题，以及由谁执行相关动作。暂时说不清的地方，直接拿小节标题来聊天里问。

## 1. Kubernetes 管理什么

官方：[概述](https://kubernetes.io/zh-cn/docs/concepts/overview/)。先读开头、“为什么需要 Kubernetes，它能做什么？”和“Kubernetes 不是什么”。

**导读：容器解决应用如何打包和运行；集群管理还需要处理放置、副本、故障恢复、访问和更新。** Kubernetes 提供 API 和控制机制，让这些要求能够被表达并持续执行。

贯穿全文的要求：运行一个 Web 应用，保持两个副本，通过稳定入口访问，并能够逐步更新版本。

这里有三个层次：镜像提供运行应用所需的内容；容器是运行实例；Kubernetes 管理承载这些实例的工作负载及其配套资源。Node 是提供运行资源的机器，可以是物理机或虚拟机；集群包含控制平面及运行工作负载的节点。

**想一想：**“成功启动过两个容器”和“持续保持两个可用副本”，多出了哪些工作？

## 2. 对象表达意图，控制器推动变化

官方：[Kubernetes 对象](https://kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/)的“对象规约与状态”；[控制器](https://kubernetes.io/zh-cn/docs/concepts/architecture/controller/)的开头和“控制器模式”。这两页值得先读。

官方原文，《控制器》：

> 在 Kubernetes 中，控制器通过监控集群的公共状态，并致力于将当前状态转变为期望的状态。

**导读：对象是 API 中持久保存的记录，控制器是执行调谐逻辑的程序。** Deployment 对象和 Deployment 控制器需要分开理解。

| 部分 | 表达什么 | 例子 |
| --- | --- | --- |
| `metadata` | 身份和组织信息 | 名称、命名空间、标签、UID |
| `spec` | 期望的配置 | 两个副本、使用哪个镜像 |
| `status` | 组件已经观测到的状态 | 当前副本、可用副本、条件 |

这是很多对象的常见结构；ConfigMap 等对象不采用同样的 `spec/status` 组织。

YAML 是对象的一种书写格式。`kubectl` 是 API 客户端：提交请求、读取对象，也能发起日志等操作。提交成功表示请求已被接受；应用是否可用，还要检查后续状态。`status` 是异步更新的观测结果，也可能暂时落后于现场。

控制循环可以概括为：观察 → 比较期望与当前状态 → 执行修正 → 再次观察。不同控制器各自负责一部分，通过 API 对象协作。资源不足、镜像不可用等条件会阻止收敛，声明期望不等于保证实现。

**想一想：**把副本数从 2 改成 3，为什么不需要指定“先在哪台机器执行哪条启动命令”？

## 3. Pod 承载实例，工作负载管理实例集合

官方：[Pod](https://kubernetes.io/zh-cn/docs/concepts/workloads/pods/)的开头、“什么是 Pod？”和“用于管理 Pod 的工作负载资源”；[Deployment](https://kubernetes.io/zh-cn/docs/concepts/workloads/controllers/deployment/)的开头和“用例”。

官方原文，《Pod》：

> Pod 是可以在 Kubernetes 中创建和管理的、最小的可部署的计算单元。

**导读：Pod 为一个或多个紧密协作的容器提供共同的运行上下文。** 同一 Pod 的容器一起调度到同一节点，共享网络上下文，可共同挂载声明的卷；它们不会因此自动共享各自镜像的根文件系统。扩大应用副本数通常是增加 Pod。

Deployment 描述一组通常用于无状态应用的 Pod 应如何运行和更新。ReplicaSet 负责维持其管理的 Pod 副本数量。典型所有权关系是：

```text
Deployment
  └─ ReplicaSet
       ├─ Pod → 应用容器
       └─ Pod → 应用容器
```

修改 Deployment 的 Pod 模板会触发新的上线过程，通常创建新的 ReplicaSet；仅修改副本数属于扩缩容，不会因此创建新的修订版本。滚动更新按策略逐步调整新旧 ReplicaSet 的副本数，可用性还取决于探针、资源和应用行为。

| 情况 | 典型处理机制 |
| --- | --- |
| Pod 内应用容器退出 | kubelet 按重启策略协调容器重启，Pod 可以仍是原来的 Pod |
| Deployment 管理的 Pod 被删除 | ReplicaSet 控制器创建替代 Pod；新 Pod 有新的 UID |
| 节点失联 | 节点检测、驱逐及工作负载控制器等机制共同参与恢复，需要时间 |

既有 Pod 不会被 Scheduler 搬到另一节点；替代 Pod 会重新参与调度。直接创建且没有控制器管理的 Pod 被删除后，不会仅因它曾存在就自动补回。

**想一想：**容器重启计数增加，与 Pod 的 UID 改变，分别说明了什么？

## 4. 组件如何分工

官方：[Kubernetes 组件](https://kubernetes.io/zh-cn/docs/concepts/overview/components/)。先读“控制平面组件”和“节点组件”。

**导读：先记住各组件负责改变什么，再记名称。**

| 组件 | 主要职责 |
| --- | --- |
| API Server | 提供 Kubernetes API，处理对象请求 |
| etcd | 保存集群的 API 数据；业务卷数据另由存储系统保存 |
| 控制器 / controller-manager | 观察对象并执行各类调谐逻辑 |
| Scheduler | 为尚未分配节点的 Pod 选择合适节点 |
| kubelet | 在节点上协调已分配 Pod 的容器运行，并报告状态 |
| 容器运行时，例如 containerd | 通过 CRI 接受 kubelet 请求，处理镜像与容器运行 |
| kube-proxy 或替代实现 | 实现 Service 流量转发相关的数据平面行为 |

对照一次创建过程：

1. 客户端向 API Server 提交 Deployment，经过请求处理后保存对象。
2. Deployment 控制器创建或调整 ReplicaSet；ReplicaSet 控制器创建 Pod 对象。
3. Scheduler 为待调度 Pod 选择节点，通过 API 记录绑定结果。
4. 节点 kubelet 观察到分配给自己的 Pod，通过运行时等机制协调启动；网络和存储实现参与准备工作。
5. kubelet 等组件报告状态，各控制循环继续运行。

这些步骤通过对象变化异步衔接，并非一次从头调用到尾的同步函数。Scheduler 负责放置决策；实际容器启动由节点侧完成。

**想一想：**Pod 尚未分配节点，与已经分配节点但镜像拉取失败，应该分别沿哪一段链路检查？

## 5. Service 让访问方与变化的 Pod 解耦

官方：[Service](https://kubernetes.io/zh-cn/docs/concepts/services-networking/service/)。先读开头、“Kubernetes 中的 Service”和普通 Service 示例。

**导读：Pod 可以被替换，调用方需要一个稳定的服务入口。** 常见的 ClusterIP Service 提供虚拟 IP；集群 DNS 提供对应服务名。Service 存在期间，后端 Pod 的替换通常不要求调用方修改目标地址。

常见的带选择算符的 Service 用标签选择后端 Pod，EndpointSlice 记录后端端点，数据平面据此转发。下面画的是逻辑关系，EndpointSlice 本身不转发业务请求：

```text
调用方 → Service 名称 / ClusterIP → 某个后端 Pod 的应用端口
                  ↑
          EndpointSlice 提供端点信息
```

Label 是对象上的键值标签；Selector 表达匹配规则。Deployment 和 Service 可以分别匹配同一组 Pod，但 Service 并不因此成为 Deployment 的子对象。

普通 ClusterIP Service 默认面向集群内访问。外部访问需要结合 Service 类型、Ingress / Gateway 及对应实现。创建一份入口规则，还需要有控制器和实际数据平面落实它。

**想一想：**两个 Pod 都 Running，但 Service 无法访问，为什么仍要检查 Selector、端点、端口和就绪状态？

## 6. 配置、存储、资源和探针各自解决什么

这些概念在主线清楚后再逐项展开。以下是导读概括，链接均为官方文档。

| 概念 | 最先理解的作用 | 官方阅读入口 |
| --- | --- | --- |
| Namespace | 为名称和资源管理提供作用域；隔离效果还需配合策略等机制 | [命名空间](https://kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/namespaces/) |
| ConfigMap / Secret | 把配置与镜像分离；Secret 用于敏感信息，仍需访问控制和存储保护 | [ConfigMap](https://kubernetes.io/zh-cn/docs/concepts/configuration/configmap/) / [Secret](https://kubernetes.io/zh-cn/docs/concepts/configuration/secret/) |
| Volume / PV / PVC | 声明文件访问和持久存储需求；PVC 是申请，PV 表示供给的存储资源 | [持久卷](https://kubernetes.io/zh-cn/docs/concepts/storage/persistent-volumes/) |
| requests / limits | requests 参与调度资源核算；limits 约束运行期资源使用 | [资源管理](https://kubernetes.io/zh-cn/docs/concepts/configuration/manage-resources-containers/) |
| startupProbe | 判断启动是否完成；配置后，成功前暂不执行存活和就绪探针 | [探针（英文）](https://kubernetes.io/docs/concepts/workloads/pods/probes/) |
| readinessProbe | 判断能否接收流量；普通 Service 通常不把未就绪端点作为常规后端 | [探针（英文）](https://kubernetes.io/docs/concepts/workloads/pods/probes/) |
| livenessProbe | 检测容器是否需要重启；达到失败阈值后由 kubelet 采取动作 | [探针（英文）](https://kubernetes.io/docs/concepts/workloads/pods/probes/) |

四个需要保留的边界：

- 修改 ConfigMap 不会普遍自动触发 Deployment 滚动更新。环境变量不会在已有进程中自动刷新；卷投射更新也有条件和传播时间，应用还需读取新内容。
- PV 生命周期可以独立于 Pod；数据是否保留还取决于回收策略、存储实现和运维操作。挂了卷不等于已经获得数据可靠性保证。
- CPU limit 可能带来节流；内存超限可能导致 OOM 终止。requests 不能简单理解为实际用量。
- Running 是 Pod 阶段，Ready 是条件。进程存在、容器运行、应用能提供服务是不同层次。

**想一想：**数据库暂时不可达时，Web 应用的 readiness 和 liveness 是否应作出相同判断？判断依据是什么？

## 7. 把完整链路讲一遍

下面是基于上述官方机制的串联推演：

> 我提交一个 Deployment，要求两个 Web 副本。控制器通过 ReplicaSet 创建 Pod；Scheduler 分配节点；kubelet 协调运行时启动容器。应用就绪后，普通 Service 的可用后端包含这些 Pod，调用方通过服务入口访问它们。某个容器退出时，节点侧按策略重启容器；某个受管理的 Pod 被删除时，副本控制机制创建替代 Pod。更新镜像所改变的是 Pod 模板，Deployment 按更新策略推进新旧副本替换。

这段话省略了鉴权、准入、网络和存储细节，但保留了对象、决策和执行的职责边界。

排查时问四个问题：**期望写在哪里？当前证据是什么？谁应该推动下一步？它被什么条件阻止？**

| 现象 | 优先核对的证据 |
| --- | --- |
| 期望两个副本，Pod 数量不足 | Deployment / ReplicaSet 状态及事件、创建是否被拒绝 |
| Pod Pending | 节点是否已分配；调度事件、资源和约束，或节点侧准备是否受阻 |
| 容器反复退出 | 容器当前及上次终止状态、退出码、日志、探针和 OOM 证据 |
| Pod 运行但业务不可访问 | Ready、Service 选择规则、EndpointSlice、端口及网络路径 |
| 新版本迟迟无法上线 | 新旧 ReplicaSet、不可用原因、更新策略及资源条件 |

这是一组定位入口，不能仅凭状态名称推断根因。例如 Pending 同时覆盖调度等待和部分启动准备阶段。

## 8. 一个 15 分钟的纸面练习

条件：一个 Deployment，两个副本，每个 Pod 一个 Web 容器；普通 ClusterIP Service 通过标签选择这两个 Pod；配置了 readinessProbe。

依次推演：

1. 一个应用进程退出：谁首先处理？Pod UID 是否一定变化？
2. 手动删除一个 Pod：谁补副本？新 Pod 是否必须在原节点？
3. 把镜像改成不存在的标签：提交成功是否代表上线成功？看哪些证据？
4. 两个 Pod 都 Running，但 readiness 失败：普通 Service 的常规后端会有什么变化？
5. 修改 ConfigMap 中作为环境变量注入的值：已有进程会立即读到新值吗？

过关标准：每题能说清对象、责任组件和至少一种可核对的证据。不要求记住所有命令；不确定的题先带回聊天讨论。

## 回看时只找对应入口

| 你的疑惑 | 回到哪里 |
| --- | --- |
| 为什么提交成功，应用还没好？ | 第 2、4 节 |
| 到底谁重启、谁补 Pod？ | 第 3 节 |
| Service 怎么知道有哪些后端？ | 第 5 节 |
| Running 为什么不代表可访问？ | 第 6、7 节 |
| 想动手验证完整过程 | [官方 Kubernetes 基础教程](https://kubernetes.io/zh-cn/docs/tutorials/kubernetes-basics/) |

本文保留为导读；后续出现疑问时，优先回到相关官方小节核对，再把确有帮助的澄清补充进来。
