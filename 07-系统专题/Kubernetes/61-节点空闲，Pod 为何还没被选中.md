# K8s · 节点空闲，Pod 为何还没被选中

[首页](../../00-学习首页.md) · [领域索引](../../学习工作台/知识地图.md) · [链路索引](../../学习工作台/五条链路.md)

## 调度器在做哪道题

假设节点可分配 CPU 为 4 核，已绑定 Pod 的有效 CPU 请求合计 3.5 核。新 Pod 需要 1 核。此时机器即便只使用 0.2 核，按请求量计算仍只剩 0.5 核。调度器要决定能否再承诺所请求的资源，瞬时空闲不能替代这个判断。

## 一轮选择经过什么

调度队列取出待调度 Pod。过滤阶段排除资源不足、不满足硬亲和性、存在不可容忍污点或卷拓扑不兼容的节点。打分插件在可行节点中综合偏好。后续可能进行预留、许可和绑定前操作，最终提交绑定。绑定完成以后交给 [节点侧](62-Pod%20已经被调度.md)。

Toleration 允许 Pod 忍受相应污点，不能保证它一定被调度到该节点。required 节点亲和性是硬条件，preferred 提供偏好。例如只容忍 GPU 污点但没有申请相应扩展资源，不等于分配到了 GPU。

## 资源请求还有哪些容易漏算的部分

简单场景中，两个常驻容器各需 300m CPU，普通顺序 init 最高需要 900m，有效需求按两阶段较大者为 900m，再考虑相应开销。可重启 init 与应用并行时需要按照实际重叠阶段重算。每种资源独立计算，不能只算 CPU 忽略内存。

观察 `kubectl describe pod NAME -n NS` 的 FailedScheduling 事件，再对比节点 Allocatable 和已请求量。聚合事件中的排除理由可能重叠。先找一台候选节点逐项验算，再决定是否需要调整申请、约束或容量。

参考 [调度框架](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/) · [资源管理](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
