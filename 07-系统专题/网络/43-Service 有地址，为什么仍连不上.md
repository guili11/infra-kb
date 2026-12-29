# 网络 · Service 有地址，为什么仍连不上

[首页](../../00-学习首页.md) · [领域索引](../../学习工作台/知识地图.md) · [链路索引](../../学习工作台/五条链路.md)

## 还原一个端口映射

假设 Service 的 port 为 80，targetPort 为 8080，后端地址是 [REDACTED_IP]。客户端连接虚拟地址的 80，实际服务应在后端 IP 的 8080 监听。声明 containerPort 本身不会让程序开始监听。先将 Service 的 selector、Pod 标签、EndpointSlice 地址和端口排成一行核对。

典型 kube-proxy 的 iptables 路径会为新连接选择端点并进行目标地址转换，后续报文沿连接跟踪状态处理，回包相应反向转换。其他数据面可用不同机制。后端扩容后，已有 HTTP 长连接可能继续访问旧端点，不能拿同一连接中的请求分布判断新连接负载均衡。

## 同节点正常，跨节点失败

同节点的报文可能只经过虚拟接口、路由或桥。跨节点还依赖底层节点互通、Pod 网段路由或隧道、策略和回程路径。隧道增加额外首部，若有效 MTU 偏小且路径 MTU 发现失效，可能出现握手成功、大响应停顿。先固定客户端、后端和消息大小，再逐一改变节点位置。

## 四组对照

1. 在服务端分别验证回环和 Pod IP。只有回环成功，检查 bind 地址。
2. 在故障客户端访问同一个后端的 Pod IP 与目标端口。若失败，检查路由、双向 NetworkPolicy 和应用监听。
3. 改用 Service IP 与 Service 端口。若只有这一步失败，检查就绪端点、流量策略和节点数据面。
4. 保持应用主机名一致再测域名。若差异仅出现在解析阶段，转到 [DNS](40-域名如何变成可连接的地址.md)。

只读线索包括 `kubectl get svc orders -n shop -o yaml` 与 `kubectl get endpointslice -n shop -l kubernetes.io/service-name=orders -o yaml`。真实排查时不要把其他节点、不同证书或不同请求内容混入同一组实验。

参考 [虚拟 IP 与代理](https://kubernetes.io/docs/reference/networking/virtual-ips/) · [网络策略](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

## 回到原始笔记

