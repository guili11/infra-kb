# K8s · 从 Sandbox Router 看 Kubernetes 组件的运行形式

[首页](../../00-学习首页.md) · [领域索引](../../学习工作台/知识地图.md) · [链路索引](../../学习工作台/五条链路.md)

## Router 自己也是一个 Pod 吗？

用 Agent Sandbox 的 Go SDK 执行 `hostname` 时，我注意到日志里出现了一个 Router。我已经领到了一个具体的沙箱，为什么 SDK 建立连接时，连的却是一个 Router Pod？这个 Router 解决了什么问题？它自己又是怎么跑起来的？

在这个 Kind 集群里，Router 是一个代理程序，用 Deployment 部署了两个副本，每个副本跑在一个 Pod 里。两个 Pod 前面有一个共同的 Service，叫 `sandbox-router-svc`。

这次本地调用中，SDK 查了这个 Service 对应的 EndpointSlice，选出一个 Router Pod 建立端口转发。随后 SDK 发出 `POST /execute`，把我领到的 Sandbox 名称和命名空间放在请求头里。Router 就知道该把请求转给哪个沙箱，最后由目标 Pod 里监听 8888 端口的 Python 服务执行命令。

所以，同一个 Router 可以把不同会话的命令送到各自的沙箱。看日志时也能分清这两个名字了。端口转发日志里出现的是 Router Pod，`hostname` 输出的是沙箱里看到的主机名。

顺着 Router 再往下想，**我知道 API Server、etcd、Scheduler 各自是干什么的，可它们自己是怎么跑起来的？** 以前说到 Pod，我很自然就会想到部署在集群里的应用，比如这次的沙箱。直到打开 `kube-system`，看到这些基础组件也出现在 Pod 列表里，我才意识到自己一直没怎么关注过 Kubernetes 自身的运行形式。

## Kubernetes 自己的组件是怎么跑的？

官方架构文档里讲的控制平面组件、节点组件和附加组件，是按职责划分的。具体到一个集群，还得看安装工具怎么部署它们。比如 kube-proxy 和 kubelet 都属于节点组件，kubeadm 默认用 DaemonSet 部署 kube-proxy，常见的 Linux 节点上则由 systemd 启动 kubelet。

下面以这次 Kind 实验为例，采用 kubeadm 的常见部署方式，etcd 在本地运行。Metrics Server 和 Agent Sandbox 是后来加装的。

| 组件 | 主要职责 | 这个环境中的典型运行形式 |
|---|---|---|
| kubelet | 根据 Pod 配置管理本节点上的容器 | 节点上的系统服务，通常由 systemd 启动 |
| containerd | 响应 kubelet 的容器运行请求，管理镜像和容器 | 节点上的系统服务 |
| kube-apiserver | 提供 Kubernetes API | 静态 Pod |
| etcd（本地） | 保存集群的 API 对象数据 | 静态 Pod |
| kube-scheduler | 为尚未绑定节点的 Pod 选择节点 | 静态 Pod |
| kube-controller-manager | 运行内置控制器，使实际状态向期望状态收敛 | 静态 Pod |
| kube-proxy | 在节点上维护 Service 转发规则 | DaemonSet 管理的 Pod |
| CoreDNS | 提供集群 DNS 解析 | Deployment 通过 ReplicaSet 管理的 Pod |
| Metrics Server | 采集节点和 Pod 的 CPU、内存用量 | Deployment 通过 ReplicaSet 管理的 Pod |
| Agent Sandbox Controller | 协调 Sandbox、预热池和 Claim 等资源 | Deployment 通过 ReplicaSet 管理的 Pod |
| Sandbox Router | 根据目标沙箱标识转发请求 | Deployment 通过 ReplicaSet 管理的 Pod |
| 本次实验的沙箱工作负载 | 运行 Python 命令执行服务 | Sandbox Controller 根据 Sandbox 创建的 Pod |

这里的“默认”要和具体安装方式放在一起看。例如，换成外部 etcd，控制平面节点上就不需要再跑本地 etcd 的静态 Pod。

### 同样能在 Pod 列表里看到，谁在管它们？

拿 Router 和 kube-proxy 来说，Router 的 Deployment 声明要有两个副本，所以即使集群只有一个节点，这个节点上也能同时跑两个 Router Pod。kube-proxy 的 DaemonSet 关心的是哪些节点需要运行它。假设再加一个符合条件的节点，DaemonSet 就会给新节点补一个 kube-proxy，Router 的期望副本数仍然是两个。

| 管理方式 | 期望配置由谁读取 | 运行位置和数量怎么确定 | 实例异常后谁处理 |
|---|---|---|---|
| 节点系统服务 | systemd 等服务管理器读取本机配置 | 在配置了服务的节点上运行 | 服务管理器按重启策略处理 |
| 静态 Pod | kubelet 直接读取本地 Pod 清单 | 固定在读取清单的节点上，无需调度 | 本机 kubelet 根据清单维持 Pod |
| DaemonSet | DaemonSet 控制器读取 API 对象 | 通常每个符合条件的节点一个 Pod，新节点加入时自动覆盖 | DaemonSet 控制器补建缺失的 Pod |
| Deployment | Deployment 和 ReplicaSet 控制器读取 API 对象 | 声明总副本数，调度器为各 Pod 选节点 | ReplicaSet 补足副本，Deployment 管理版本更新 |
| Sandbox | Sandbox Controller 读取 Sandbox 对象 | 根据单个沙箱的运行状态和模板管理底层 Pod | 控制器按运行模式和失败策略处理，挂起时允许没有 Pod |

还要区分容器重启和 Pod 补建。比如 Router 进程退出了，Pod 还在，本机 kubelet 会按重启策略重启容器。假如整个 Router Pod 被删除，ReplicaSet 发现少了一个副本，就会创建一个新的 Pod。

## 那 kubelet 和 containerd 为什么是系统服务呢？

以前想一个 Pod 是怎么跑起来的，我一直默认节点上已经有 kubelet 和 containerd 这两个服务了。现在把各个组件的运行形式放在一起看，我才开始想，为什么偏偏是这两个程序，通常要交给操作系统来启动和管理？

假设一个 Pod 要跑到这个节点上，节点起码得知道有这么一件事。调度器选好节点，绑定结果体现在 Pod 的 `spec.nodeName` 上。节点上的 kubelet 一直通过 API Server 关注分配给自己的 Pod，才能发现这次分配。

可就算知道了要跑哪个 Pod，节点也得有能力把它跑起来。kubelet 根据 Pod 配置发起 CRI 请求，containerd 的 CRI 插件结合请求参数、镜像配置和运行时默认值，为容器准备 OCI 运行配置。以我们用的 Linux 运行环境为例，后面再通过 shim 调用 runc，把容器里的进程启动起来。

在这个节点上，systemd 负责启动和守护 kubelet 与 containerd。这样一来，节点刚启动时就能建立起运行 Pod 所需的基础能力。

这次我想记下来的一个习惯，是以后再看一个系统时，留意一下那些我一直默认它们已经在运行的基础服务。平时沿着一次请求看，很容易从“服务已经启动”开始。把时间往前推到机器刚开机的时候，就能看出整个系统最先依赖哪些东西。

## 控制节点也有 kubelet 和 containerd 吗？

我再回头看 Kubernetes 官方的集群架构图，才发现自己为什么会有这个疑问。

![Kubernetes 集群组件示意图，左侧虚线框标注控制平面，右侧三个节点均画出了 kubelet 和 kube-proxy](../../assets/kubernetes-cluster-architecture-zh.png)

图源：[Kubernetes 官方中文文档《Kubernetes 架构》图 1](https://kubernetes.io/zh-cn/docs/concepts/architecture/)

看图时，我很自然地把左边的蓝色虚线框当成了一台控制节点，和右边三台工作节点一一对照。右边每个节点都画了 kubelet，左边却找不到它。可 API Server、etcd、Scheduler 和 Controller Manager 在我的集群里明明也跑在 Pod 里，那控制节点上靠谁把它们启动起来？

再看图例，左边写的是**控制平面**。我当时把两个视角混在了一起。

- **从逻辑架构看**，我关心的是集群里有哪些组件，各自承担什么职责，相互如何通信。蓝色虚线框把承担控制平面职责的组件圈在了一起。
- **从实际部署看**，我关心的是这些组件运行在哪个节点上，以什么形式运行，由谁启动和管理。要回答这些问题，就得把承载控制平面的节点也展开来看。

右边三个节点其实也都没画出容器运行时。按这张图逐台清点机器上运行的程序，就会漏掉这些支撑 Pod 运行的基础服务。

在我们这个 Kind 集群里，**控制节点同样运行着 kubelet 和 containerd**。它具备和工作节点一样的 Pod 运行能力，还承担了运行控制平面组件的职责。我们的集群只有一个节点，所以控制平面、Router 和沙箱都跑在同一个节点上。

### 为什么用静态 Pod 启动控制平面？

拿 API Server 来说，我也希望把它打包成容器镜像，方便管理版本和运行环境，还能让 kubelet 负责容器的启动和重启。

可按平时创建 Pod 的流程，先得把 Pod 配置提交给 API Server，再由调度器选出节点，节点上的 kubelet 才知道该运行这个 Pod。第一次部署 API Server 时，连提交配置的地方都还没起来，怎么走这条路？

**能不能保留容器化带来的便利，直接在控制节点本地把 API Server 启动起来？**

前面说的两个系统服务正好派上了用场。节点上已经有 kubelet 能读懂 Pod 配置，也有 containerd 能启动容器。只要让 kubelet 从本地拿到配置，它就可以先把 API Server 跑起来。

kubeadm 把这四个组件的 Pod 清单写到控制节点的 `/etc/kubernetes/manifests/` 目录里。kubelet 监视这个目录，直接在本机创建和管理清单里描述的 Pod。这就是这里用到的**静态 Pod**。

```text
普通 Pod    API Server 中已分配给本节点的 Pod ──┐
                                               ├─→ kubelet → containerd → shim → runc
静态 Pod    本节点上的 Pod 清单 ────────────────┘
```

从 kubelet 的角度看，两条路径的主要区别在于从哪里拿到 Pod 的期望配置，以及运行节点是怎么确定的。静态 Pod 的清单放在哪个节点，就由哪个节点的 kubelet 管理。这样，**控制平面可以在 API 和调度能力尚未就绪时启动，同时复用容器镜像和 kubelet 的生命周期管理能力**。这就解决了集群的自举问题。

等 API Server 可用后，kubelet 会尝试为每个静态 Pod 创建一个镜像 Pod（Mirror Pod）。在 Headlamp 的 `kube-system` 里看到的就是这些记录。即使删掉镜像 Pod，本地清单仍在，实际的静态 Pod 也会继续运行。

## kubelet 的存在，让 node节点有意义。

想到 kubelet 在节点上做的事，我又回头看了一眼自己的 Kind 集群。同一个 `agent-sandbox-control-plane`，用 `docker ps` 看，它是一个容器，用 `kubectl get nodes` 看，它却是一个节点。这里并没有多出一台独立的宿主机。那它凭什么就成了一个 Node？

把刚才那次调度再往前看一步。调度器要把 Pod 分配给这个环境，总得有个名字能指向它，还要知道它有多少可分配资源、当前是否就绪。Kubernetes 用 Node 对象来表示这些信息。等调度器把这个名字写进 Pod 的 `spec.nodeName`，又得有一个对应的 kubelet 认领这份工作。

在 Kind 里，节点容器内部运行着自己的 kubelet 和 containerd。通常，kubelet 用自己的节点身份向 API Server 注册，持续汇报节点状态、更新 Lease 维持心跳。**一个环境有了独立的节点身份，有 kubelet 代表它和控制平面交互，也有能力在本地运行 Pod，就可以作为一个节点参与集群工作。**

这也是为什么同一台电脑上可以用 Kind 建出多个节点。每个节点容器有自己的名字和 kubelet，调度器可以把 Pod 分别安排到它们上面。至于底下有几台宿主机，是另一个问题。宿主机一关，这几个节点就会一起停下来。

## 三个控制节点，谁接收 API 请求，谁负责调度？

| 组件 | 实例数 | 本次 Kind 集群中的分工 | 高可用机制 |
|---|---:|---|---|
| kube-apiserver | 3 | 3 个实例都能接收请求 | Envoy 在健康实例间轮询分配新 TCP 连接 |
| kube-scheduler | 3 | 1 个负责调度，2 个备用 | 通过 Lease 选举 Leader |
| kube-controller-manager | 3 | 1 个运行控制循环，2 个备用 | 通过独立的 Lease 选举 Leader |
| etcd | 3 | 1 个 Leader，2 个 Follower | Raft 共识，写入需至少 2 个成员确认 |

## 从运行形式看一个组件在系统里的位置

把这几个组件放在一起看，我觉得最有意思的地方是，同样是集群运行需要的东西，为什么有的要随操作系统启动，有的可以交给 Kubernetes 管？即使都交给 Kubernetes 管，为什么我这个集群有五个节点，kube-proxy 就有五个 Pod，CoreDNS 却只跑了两个？

**系统服务。** 我把 kubelet 和 containerd 理解为这个集群在每个节点上赖以运行的基础。一个 Pod 被分配过来，得有 kubelet 知道这件事，还得有容器运行时把它跑起来。平时说“交给 Kubernetes 启动一个 Pod”，其实已经默认这两个服务在工作了。再往下追一层，在我们这个环境里，是节点上的 systemd 先把它们启动起来。

**静态 Pod。** API Server、etcd、Scheduler 和 Controller Manager 也都是这套控制平面的基础组件。它们可以直接作为系统服务运行，但既然控制节点上已经有 kubelet 和 containerd，就可以复用这套能力。把组件做成镜像，版本跟着镜像走，升级时可以通过更新清单里的镜像版本来替换容器。再把清单放在节点本地，kubelet 就能在 API Server 和调度器启动之前把它们拉起来。这样既方便容器化管理，也解决了自举问题。

**DaemonSet。** 到了 kube-proxy 这里，我关心的是每个节点本地都要有人做这件事。在我们的集群里，kube-proxy 要在各个节点上维护 Service 的网络转发规则。假如五个副本全跑在同一台机器上，数量虽然够了，另外四台机器上的规则谁来维护？所以 DaemonSet 要保证的是每个符合条件的节点上都有一个副本。

**Deployment 和 ReplicaSet。** CoreDNS 同样是集群里的基础设施，但它给整个集群提供 DNS 解析服务。各节点上的 Pod 可以通过同一个 `kube-dns` Service 发起查询，任意一个就绪的 CoreDNS 副本都能回答。这里要声明的是整个集群需要几个副本。Deployment 管理版本和滚动更新，ReplicaSet 负责维持相应版本的副本数。Sandbox Router 和 Metrics Server 也是这样部署的。

说到这里，“跑在哪儿都行”还得加个条件。调度器要考虑资源是否够用、Pod 能否容忍节点上的污点，以及副本之间有没有分布要求。比如这次我希望两个 Router 副本分别落在两个 Worker 上。**如果再加一个 Worker，kube-proxy 要跟着多一个，Router 仍然只需要两个。** 这就是要求副本分散和要求每个节点都有一份的区别。

### Metrics Server 要采集每个节点的指标，为什么用 Deployment？

按刚才的思路，我又想到了 Metrics Server。它要看每个节点的 CPU、内存用量，还得知道上面各个 Pod 用了多少资源。看起来它和节点的关系也很紧密，为什么五个节点只跑了一个 Metrics Server？

我想到的是，查一台机器的资源用量，发起查询的程序完全可以在别处运行。顺着这个思路再问一步，**远程查询发给谁？谁在节点上把数据准备好？**

之前安装 Metrics Server 时碰到的证书错误，正好把这条路径暴露出来了。报错里有一个地址 `https://<节点 IP>:10250/metrics/resource`。这个端口上接收请求的就是 kubelet。

在我们的 Linux 节点上，kubelet 可以通过内置的 cAdvisor 或容器运行时获取资源统计，再通过这个 HTTPS 接口提供给 Metrics Server。Metrics Server 从 Node 对象里取得节点地址和 kubelet 端口，逐个拉取指标。这里远程发出的是一次 HTTP 查询，节点上已有程序负责采集。直接访问节点地址也就用不着 kube-proxy 为 Service 做转发。

这样看，kubelet 和节点的关系就更清楚了。它代表这个节点接收分配给自己的工作，向控制平面汇报节点和 Pod 的状态，还要定期续约自己的 Lease，让控制平面知道这个节点仍在维持心跳。多加一个节点，就多了一个需要独立汇报状态的 kubelet。对 Metrics Server 来说，只是多了一个采集地址。

### 既然可以远程查询，哪些工作还得在每个节点上做？

同样是监控，换成 Node Exporter 就很容易看出区别。要知道每台机器的网卡收发了多少数据、磁盘发生了多少次读写，就得有程序去读各自的 `/proc` 和 `/sys`。Node Exporter 在节点本地读，再把指标提供给 Prometheus 远程采集。Metrics Server 能集中部署，也是因为节点上已经有 kubelet 提供了它需要的接口。

| 常用 DaemonSet 部署的组件 | 留在节点本地做的工作 |
|---|---|
| Node Exporter | 读取本机内核暴露的 CPU、磁盘和网卡统计 |
| Fluent Bit | 持续读取本机容器日志文件，把新日志发送到集中存储 |
| kube-proxy | 随 Service 和 EndpointSlice 变化更新本机的网络转发规则 |
| CSI Node Plugin | 在 Pod 所在节点挂载和卸载卷 |
| NVIDIA Device Plugin | 发现本机 GPU，向本机 kubelet 注册设备并报告健康状态 |

这些程序也可以由操作系统管理。用 DaemonSet 的好处是把“哪些节点需要这份本地能力”交给 Kubernetes 持续维护。比如给 GPU 节点打上标签，让设备插件只覆盖这些节点。新加入一台符合条件的机器，DaemonSet 就会给它补上插件。

### 以后看其他系统时


以后再看一个新系统，我会先问两个问题。**系统刚启动时，哪些程序必须先跑起来，后面的工作才能交给它管理？系统运行起来以后，多加一台机器，哪些组件也必须跟着多一份？** 这两问能帮我看清一个组件依赖谁启动、它负责哪一段工作，以及它的数量究竟跟什么有关。

## 参考资料

- [Go SDK 的隧道实现](https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.15/clients/go/sandbox/tunnel.go) · [Router 请求约定](https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.15/sandbox-router/README.md#request-contract)
- [Kubernetes 组件](https://kubernetes.io/zh-cn/docs/concepts/overview/components/) · [集群架构](https://kubernetes.io/zh-cn/docs/concepts/architecture/)
- [kubeadm 的 kube-proxy 配置](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/control-plane-flags/) · [kubelet 与 systemd](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/kubelet-integration/)
- [kubeadm 实现细节](https://kubernetes.io/docs/reference/setup-tools/kubeadm/implementation-details/) · [DaemonSet](https://kubernetes.io/zh-cn/docs/concepts/workloads/controllers/daemonset/)
- [Deployment](https://kubernetes.io/zh-cn/docs/concepts/workloads/controllers/deployment/) · [静态 Pod 与镜像 Pod](https://kubernetes.io/docs/concepts/workloads/pods/static-pods/)
- [Kubernetes 容器运行时接口](https://kubernetes.io/zh-cn/docs/concepts/containers/cri/) · [containerd 的 CreateContainer 实现](https://github.com/containerd/containerd/blob/main/internal/cri/server/container_create.go)
- [Kubernetes 节点与心跳](https://kubernetes.io/zh-cn/docs/concepts/architecture/nodes/) · [Kind 的节点模型](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [资源指标管道](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/) · [Metrics Server 的网络要求](https://github.com/kubernetes-sigs/metrics-server#requirements) · [设备插件](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)
