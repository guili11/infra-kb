# KCE 容器系统实践教程

用一个实验 Pod 追踪从 Kubernetes API 接收请求，到 Worker 上出现容器进程的过程。每到一层，记下对应的对象、标识符和现场证据。

```text
Pod 对象与 UID → Scheduler 绑定节点 → kubelet 调用 CRI
→ Pod Sandbox 与容器 ID → containerd task → 宿主机 PID
```

镜像拉取、Sandbox 网络和卷准备各有依赖，部分工作可能交错进行。实验以事件、状态和日志所能证明的顺序为准。KCE 控制面按托管服务处理，先从 API 对象和 Events 观察调度，控制面日志以云平台实际提供的能力为准。

## 阶段 0：确认观察入口

当前有两台 Worker，已验证能经 SLB 通过 SSH 访问 Worker 2，并在该节点运行 `kubectl`。之前记录的 Kubernetes 和 containerd 版本分别为 `v1.36.3` 和 `2.3.7`。

以下命令在 **Worker 2 的 SSH 会话**执行。`kubectl` 查询集群 API，`crictl` 通过 CRI 查询本机运行时，`ctr` 查询本机 containerd。`ctr -n k8s.io` 的命名空间属于 containerd。

```bash
kubectl get nodes -o wide -L kubernetes.io/hostname
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
command -v crictl ctr
crictl pods
crictl ps
ctr -n k8s.io tasks list
```

**已观察到** `crictl pods` 在 Worker 2 执行成功，输出 8 个 `Ready` 的本地 Sandbox。CoreDNS `coredns-example` 对应的短 Sandbox ID 是 `SANDBOX_ID`。Sandbox 的 `Ready` 表示运行时报告该 Sandbox 已就绪。应用容器是否就绪由 Kubernetes 的 Pod 状态单独体现。`crictl ps --pod SANDBOX_ID` 和 `ctr -n k8s.io tasks list` 的现场结果待记录。若该 Sandbox 已重建，从 `crictl pods` 取最新 ID。

**完成标准**是能列出集群节点、本机 Sandbox 和容器，以及 containerd task 对应的宿主机 PID。如果某层访问失败，先保存完整报错，再检查工具是否存在、连接的是哪个运行时 socket。跨节点实验前另行验证能独立登录 Worker 1。

## 阶段 1：追踪一个 Pod 到宿主机进程

### 1. 创建单容器实验 Pod

根据阶段 0 的节点列表，将 `WORKER2_HOSTNAME_LABEL` 换成 Worker 2 的 `kubernetes.io/hostname` 标签值，将镜像占位符替换为 Worker 能访问、含 `sleep` 命令的实验镜像。`nodeSelector` 缩小候选范围，仍由 Scheduler 完成绑定。清单使用专用命名空间。首次执行前可用 `kubectl get namespace container-system-lab` 确认名称可用。

将以下清单存为 Worker 2 上的 `pod-lifecycle.yaml`。

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: container-system-lab
---
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle-demo
  namespace: container-system-lab
spec:
  automountServiceAccountToken: false
  restartPolicy: Never
  nodeSelector:
    kubernetes.io/hostname: "WORKER2_HOSTNAME_LABEL"
  containers:
    - name: demo
      image: "YOUR_APPROVED_IMAGE_WITH_SLEEP"
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: 10m
          memory: 16Mi
        limits:
          cpu: 100m
          memory: 64Mi
```

```bash
kubectl apply -f pod-lifecycle.yaml
kubectl -n container-system-lab get pod lifecycle-demo -o wide
kubectl -n container-system-lab describe pod lifecycle-demo
kubectl -n container-system-lab get pod lifecycle-demo \
  -o jsonpath='{.metadata.uid}{"\n"}{.spec.nodeName}{"\n"}{.status.containerStatuses[?(@.name=="demo")].containerID}{"\n"}'
```

记录 UID、分配的节点、`Scheduled` 事件和 `demo` 的容器 ID。容器 ID 可能带 `containerd://` 前缀。若 Pod 未分配节点，先查调度事件。若已分配节点但没有容器 ID，先查节点侧事件，再继续追踪。

### 2. 从 Sandbox 对到容器和 PID

在 `.spec.nodeName` 指定的 Worker 上运行以下命令。把 `SANDBOX_ID` 换成查到的 ID，把 `HOST_PID` 换成与 `demo` 容器完整 ID 对应的 task PID。

```bash
crictl pods --namespace container-system-lab --name lifecycle-demo
crictl inspectp SANDBOX_ID
crictl ps --pod SANDBOX_ID --name demo --no-trunc
ctr -n k8s.io tasks list
ps -p HOST_PID -o pid,ppid,comm,args
cat /proc/HOST_PID/cgroup
```

用 Sandbox 的 metadata UID 对上 API 中的 Pod UID，再把 `crictl ps` 的容器 ID 对上 API 和 containerd task。确认 `ps` 看到的命令是实验容器启动的 `sleep`。若容器已退出或重建，重新查询容器 ID 和 PID。

| 证据 | 实测值 |
| --- | --- |
| Pod UID 与分配节点 | 待填 |
| CRI Sandbox ID 与 metadata UID | 待填 |
| `demo` 容器 ID 与 containerd task ID | 待填 |
| 宿主机 PID 与命令行 | 待填 |
| 调度及容器启动事件 | 待填 |

**完成标准**是用实际输出把这些标识符串起来。取证完成后，删除实验 Pod。若之后不复用这个由实验创建的命名空间，且已确认没有其他资源，再按需删除命名空间。

```bash
kubectl -n container-system-lab delete pod lifecycle-demo
```

## 后续专题

| 阶段 | 动手实验 | 要留下的证据 |
| --- | --- | --- |
| 2 · 镜像与运行时 | 用集群允许的镜像比较首次启动与缓存命中，查看镜像、content 和 snapshot。 | 镜像引用与 digest、拉取事件、snapshot 和 rootfs 的对应关系。 |
| 3 · Linux 隔离 | 对照宿主机与容器的进程视图，查看 `/proc/<PID>/ns/`、`cgroup` 和 `mountinfo`。 | Namespace 标识、cgroup 路径、CPU 和内存配置对应的内核状态。 |
| 4 · 网络 | 把两个实验 Pod 调度到不同 Worker，对照接口、Pod IP、路由和跨节点通信，再通过 Service 重测。 | CNI 配置与节点网络观察、Pod IP、Service 与 EndpointSlice 的对应关系。 |
| 5 · 存储 | 先测试 `emptyDir` 在同一 Pod 容器重启和 Pod 重建时的行为，再追踪现有 StorageClass 对应的 PVC。 | PVC/PV、CSI 事件、容器 mountinfo，以及实验卷回收策略。 |
| 6 · 排障 | 在实验 Pod 中分别制造调度条件不匹配、镜像拉取失败和进程退出。 | 首条有效 Events、失败所在层、CRI 状态和可用的节点日志。 |

现有 CoreDNS 案例已提供一个调度阶段的对照。第三个副本 `Node: <none>`，`PodScheduled: False`，Events 显示两台节点都受反亲和性约束。成功实验则继续追到节点上的容器进程。

参考 [Pod 生命周期](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)、[将 Pod 分配到节点](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)和 [使用 crictl 排查节点](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/)。
