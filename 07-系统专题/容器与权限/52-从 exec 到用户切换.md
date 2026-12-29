# 权限 · 从 exec 到用户切换

[首页](../../00-学习首页.md) · [领域索引](../../学习工作台/知识地图.md) · [链路索引](../../学习工作台/五条链路.md)

## 为什么非 root 程序启动后可能有权限

对普通无特权文件，忽略 root 特殊规则时，exec 后的 Ambient 保留，Permitted 来自保留的 Ambient，Effective 也获得这些位。一般公式还包含 Inheritable 与文件继承位的交集、文件 Permitted 与 Bounding 的交集。Ambient 必须同时属于 Permitted 和 Inheritable。执行带文件能力或 set-ID 等特权文件会改变这套推导。

## 为什么 su 后结果变了

启动程序、改变 UID 和再 exec 是三个检查点。通常从全套 root 身份切到全套非零 UID 时，内核会清理相应能力集。securebits、keepcaps、程序主动调整、PAM 和后续 exec 都可能影响实测。保留 Permitted 也不能直接推出 Effective 或 Ambient 保留。不能把所有 su 实现概括为无条件清零。

在启动进程、exec 会话和切换后分别看 `grep -E '^(Uid|Gid|Cap|NoNewPrivs)' /proc/self/status`。这里 self 指执行 grep 的进程，若要追踪原进程，直接读其 PID 对应的 status。

## 开发机的需求边界

Pod 层可设身份默认值，容器层可覆盖重叠字段，能力列表在容器层配置。kubectl exec 常规接口没有为每次会话任意指定 Linux UID 的参数。固定账号会话和多账号登录应分别设计。后者还涉及认证、审计、工作目录隔离和身份切换权限。能进入容器并不自动获得切换账号的权限。

参考 [capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html) · [安全上下文](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)

## 回到原始笔记

