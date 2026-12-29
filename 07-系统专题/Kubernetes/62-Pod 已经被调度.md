# K8s · Pod 已经被调度

[首页](../../00-学习首页.md) · [领域索引](../../学习工作台/知识地图.md) · [链路索引](../../学习工作台/五条链路.md)

## kubelet 看到了什么

设 nodeName 已经绑定。kubelet 观察分配给本节点的 Pod，更新本地期望状态，按 Pod 协调工作。同步会重复执行。重试时先对照运行时状态，所以观察到多条同步日志并不等于创建了多个实例。

1. **接纳并准备依赖。** 检查节点约束，准备目录、Secret、ConfigMap 等。卷管理器协调挂载，CSI 场景可能涉及控制面附加及节点侧发布。镜像预拉与部分准备动作能独立发生。
2. **建立 PodSandbox。** 常规 Linux CRI 实现会准备网络命名空间并调用 CNI。hostNetwork 和不同运行时有各自分支。PodSandbox 是 CRI 的隔离环境抽象，不能据此推断一定有 MicroVM。
3. **启动容器。** 确保镜像可用，生成配置，CreateContainer 后 StartContainer。普通 init 顺序成功后再进入业务容器阶段。可重启的 sidecar init 有不同的继续条件。
4. **确认可用。** postStart 和入口程序可能并发。慢 hook 会拖慢启动管理。配置 startupProbe 时，其成功之前暂不执行 readiness 和 liveness。readiness 失败通常令端点失去就绪资格，liveness 连续失败达阈值会触发容器终止及相应重启策略。
5. **回收。** 删除进入宽限期，preStop 占用这段预算，运行时发送停止信号，超时后强制结束。端点更新和节点关闭可能并发。卸卷、网络清理和 sandbox 删除需要各自验证。

## Pending 从哪查起

先看 `kubectl describe pod NAME -n NS`。没有绑定节点就查调度事件与资源请求。已绑定时按 FailedMount、FailedCreatePodSandBox、ErrImagePull 和 init 状态分流。Running 仍可能没有 Ready，继续检查探针和依赖。重启后用 `kubectl logs NAME -n NS -c CONTAINER --previous` 查上一个实例。

QoS 中 Guaranteed、Burstable、BestEffort 与资源声明有关。经典容器级配置下，每个容器的 CPU 和内存 requests 与 limits 均设置且分别相等，可满足 Guaranteed 条件。节点压力驱逐还要结合是否超 request、优先级和用量，不能仅按 QoS 排序。

参考 [Pod 生命周期](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) · [CRI](https://kubernetes.io/docs/concepts/architecture/cri/) · [驱逐](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)

术语说明：历史记录中的 QS 仍未确定具体所指，此处 QoS 仅按 Kubernetes 术语讲解。

## 回到原始笔记

