# Kubernetes 对象与容器运行环境

[返回知识拓扑](./容器系统研发知识拓扑.md)

从一个容器实例的需求出发，先确定它该写进哪个对象，再沿着字段找到负责实现它的组件。本文分四部分，前两部分讲对象和 Pod，第三部分将单个实例扩展成服务，第四部分追踪配置如何影响 Linux 进程。

## 第一部分　Kubernetes 怎样描述集群

### 1. 对象是集群中一条有身份的记录

假设你需要运行一个 Web 进程。写在本地的 YAML 是一份清单。通过 API 创建 Pod 后，集群里就有了一个可查询、有独立身份的对象。此时进程可能还没有启动。删除本地清单也不会删除集群中的对象。

Kubernetes 用对象记录工作负载、可用资源和运行策略。官方所说的“意向表达”（Record of Intent），可以从持续性理解。客户端退出后，系统仍能读到你提交的要求，继续协调它的实现。对象能长期保存，也可以被修改、删除或替换。

### 2. 从 API 地址看懂 Group、Version、Resource、Kind 和 Object

以查询 `lab` 中名为 `web` 的 Deployment 为例。

```text
GET /apis/apps/v1/namespaces/lab/deployments/web
          │    │             │       │        └─ name
          │    │             │       └─ resource
          │    │             └─ namespace
          │    └─ version
          └─ API group
```

| 概念 | 在这个请求里 | 含义 |
| --- | --- | --- |
| API Group | `apps` | 将相关 API 组织在一起 |
| Version | `v1` | 选择读写对象时使用的 API 表示，清单写 `apiVersion: apps/v1` |
| Resource | `deployments` | API 路径中可操作的资源集合，去掉末尾的 `/web` 即可列出这个集合 |
| Kind | `Deployment` | 返回内容的类型，决定按什么结构解读数据 |
| Object | `lab` 里的 `web` | 集合中这一个具体实例，有独立的 UID |

Pod 属于核心组，路径是 `/api/v1/namespaces/lab/pods/lock-test`，清单写 `apiVersion: v1`。同一资源即使支持多个 API 版本，经不同版本读取也可以是同一个对象。

### 3. 先看资源之间的分工

| 需求 | 主要对象 | 它们分别管什么 |
| --- | --- | --- |
| 运行实例 | Pod、Node | 一个描述运行单元，一个表示承载它的节点 |
| 管理一组实例 | Deployment、ReplicaSet、StatefulSet、DaemonSet、Job | 发布、副本数、稳定身份、按节点部署、一次性任务 |
| 访问实例 | Service、EndpointSlice、Ingress | 稳定入口、后端地址、HTTP 路由 |
| 交付配置 | ConfigMap、Secret | 普通配置和敏感数据 |
| 保留数据 | PVC、PV、StorageClass | 存储申请、存储供给、供给方式 |
| 管理资源与身份 | ResourceQuota、LimitRange、ServiceAccount、Role、RoleBinding | 总量、单项约束、身份与授权 |
| 选择运行环境或扩展 API | RuntimeClass、CRD | 选择运行时处理程序、定义新的资源类型 |

### 4. 通用结构与类型专属结构

| 字段 | 例子 | 存在的意义 |
| --- | --- | --- |
| `apiVersion` | Deployment 用 `apps/v1`，Service 用 `v1` | 选择 API 组和版本，确定服务端如何理解字段 |
| `kind` | `Deployment` 或 `Service` | 决定对象类型。同样的 `spec.selector` 在两种对象中结构和用途不同 |
| `metadata` | `lab` 中的 `web` | 记录身份和管理信息。两种资源可以同名 |
| `spec` | `replicas: 2` | 保存这类对象需要实现的目标 |
| `status` | `availableReplicas: 1` | 报告已观察到的结果。创建清单通常不填，读取时才看到 |

这五部分是常见模式。ConfigMap 用 `data` 保存内容，RuntimeClass 把 `handler` 放在顶层。判断一个字段能否使用，先确定资源类型和版本。

`apiVersion` 和 `kind` 合称 TypeMeta。常规对象共用 ObjectMeta。**spec 和 status 的内容要看 kind**，例如 PodSpec 里有容器列表，DeploymentSpec 里有副本数。后文中的 `Pod.spec` 表示以 Pod 为根读取 `spec`，实际 YAML 中不用再写一层 `Pod`。

### 5. Metadata｜对象的身份、关联和生命周期

先读下面这份独立 Pod 清单。第一次阅读抓住 `name`、`namespace`、`uid`、`labels`、`annotations` 即可。其余字段在处理并发更新、归属和删除时回查。

**读 metadata 时，先分清哪些信息由你声明，哪些是系统返回给你看的。** 下面覆盖普通 API 对象的全部 15 个 ObjectMeta 顶层字段。`apiVersion` 和 `kind` 与 `metadata` 同级。列表响应的 `metadata` 另用 ListMeta。

| 想弄清的事 | 对应字段 |
| --- | --- |
| 对象叫什么，是哪一次创建的？ | name、generateName、namespace、uid |
| 怎样选中它，怎样附加信息？ | labels、annotations |
| 谁改了什么，控制器看到最新要求了吗？ | resourceVersion、generation、managedFields |
| 谁拥有它，何时可以删除？ | ownerReferences、creationTimestamp、deletionTimestamp、deletionGracePeriodSeconds、finalizers |
| 旧客户端曾如何取得对象路径？ | selfLink（已弃用） |

假设平台要在 `lab` 命名空间创建一个用于内存锁定实验的 Pod。下面是用户提交的示意清单。后文的字段片段分别来自不同场景，不能全部拼到这份清单里。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: lock-test
  namespace: lab
  labels:
    app: lock-test
    group: experiment
  annotations:
    sandbox.io/memlock: "unlimited"
spec:
  containers:
    - name: worker
      image: busybox:1.36
      command: ["sleep", "3600"]
```

这里有两个 `name`。`metadata.name` 标识整个 Pod，`spec.containers[0].name` 标识 Pod 内的容器。这个容器只保持运行，方便观察，清单本身没有执行内存锁定测试。

#### 01 · name｜给对象一个可重复使用的名字

**通常由创建者指定。** 例中执行 `kubectl get pod lock-test -n lab` 就能找到目标。名称一旦创建不能原地修改。删除完成后，同一名称可以再次使用。

名字让操作者能稳定地寻址。`lab` 里可以同时有名为 `lock-test` 的 Pod 和 Service，因为它们属于不同资源类型。切换同一资源的 API 版本不会产生另一个同名对象。

#### 02 · generateName｜由服务端为同类实例分配名字

**创建者提供前缀，服务端生成 name。** 把示例的 `name` 换成下列字段，分别发起两次创建请求。

```yaml
metadata:
  namespace: lab
  generateName: lock-test-
```

可能得到 `lock-test-j8vxk` 和 `lock-test-p4d7w`。并行实验可以共用模板，无需各客户端协调编号。若同时提供 `name`，以 `name` 为准。要生成新实例，使用创建请求，如 `kubectl create -f pod.yaml`。

#### 03 · namespace｜限定名字在哪个范围内有效

**请求方指定或由客户端采用默认值。** `lab/lock-test` 与 `prod/lock-test` 可以是两个不同的 Pod。排障时省略 `-n lab`，可能查不到目标，甚至查到另一个环境的同名对象。

Node、PersistentVolume、RuntimeClass 等集群级资源没有这个字段。Namespace 与 Linux namespace 处于不同层次，前者不会自动隔离网络流量。

#### 04 · uid｜区分同名对象的不同生命周期

**由 API 服务端生成。** 假设第一次创建的 `lab/lock-test` 的 UID 简写为 `A`，删除重建后为 `B`。延迟到达的清理任务仍指向 `A`。若插件仅凭名字删除缓存，就可能误删 `B` 的数据。

运行时开发中，按 Pod 生命周期管理的资源应核对 Pod UID。若资源属于单次容器实例，还要区分容器 ID，因为同一 Pod 内的容器也会重启。

#### 05 · labels｜让对象能被成组选择

**用户或控制器写入。** 示例中 `app=lock-test` 表示应用，`group=experiment` 表示实验组。执行下面的只读查询，就能找出该应用的实验组 Pod，无需预先知道每个名字。

```bash
kubectl get pods -n lab -l app=lock-test,group=experiment
```

同样的机制也用于 Service 选择后端。修改标签可能改变流量去向。若使用 Deployment，给它创建的 Pod 打标签要写在 `spec.template.metadata.labels`，只改 Deployment 自己的标签不会给 Pod 打标签。

#### 06 · annotations｜让组件携带和读取额外约定

**用户、平台或工具写入。** `sandbox.io/memlock: "unlimited"` 是此前实验的平台约定。普通标签选择器不能按这个注解筛选 Pod。注解值是字符串，可承载比标签更复杂的信息。

在当时的环境里，插件读取注解并在创建容器时调整 `RLIMIT_MEMLOCK`。看到注解只能证明对象上有这条信息。验证是否生效，还需在目标用户的进程中检查限制，并实际调用 `mlock`。事后修改注解也不会自动重放容器创建回调。

如果由 Deployment 创建 Pod，这个约定要放在 `spec.template.metadata.annotations`。给 Deployment 本身加同名注解，默认不会传给 Pod。

#### 07 · resourceVersion｜防止旧数据覆盖新修改

**服务端维护，客户端按接口要求原样传回。** 甲乙同时读取同一 Deployment，拿到 `resourceVersion: "810"`。甲先更新成功。乙带着旧版本执行完整对象更新（PUT），服务端会拒绝这个过期更新，返回 `409 Conflict`。乙可重新读取对象，合并自己的修改再提交。

这个值也用于 List/Watch 的衔接。把它当作不透明字符串，不用差值推算发生了几次更新。不同写入方式的并发控制语义有差异。

#### 08 · generation｜标识期望变到了哪一代

**服务端按资源类型维护。** 下面是一份 Deployment 的返回片段，假设刚把副本数从 2 改为 3。

```yaml
metadata:
  generation: 6
  resourceVersion: "823"
spec:
  replicas: 3
status:
  observedGeneration: 5
  availableReplicas: 2
```

当前期望已到第 6 代，状态只确认控制器观察到第 5 代。等 `status.observedGeneration` 追到 6，仍要看可用副本数和状态条件才能判断上线结果。仅更新 Deployment 的状态通常会改变 `resourceVersion`，不会增加 `generation`。

`observedGeneration` 属于该资源的 status。并非每种资源都有它，哪些修改推进 generation 也取决于资源定义。

#### 09 · managedFields｜记录字段由哪个管理者维护

**API 服务端维护。** 假设发布工具管理镜像，容量工具管理副本数。下面是容量工具对应的精简返回片段。

```yaml
metadata:
  managedFields:
    - manager: capacity-tool
      operation: Apply
      apiVersion: apps/v1
      fieldsType: FieldsV1
      fieldsV1:
        f:spec:
          f:replicas: {}
```

若另一个管理者用 Server-Side Apply 尝试把副本数改成不同值，就可能遇到字段归属冲突。这个记录帮助定位双方争用的字段。`manager` 表示管理者标识，不能代替安全审计日志。

```bash
kubectl get deployment web -n lab -o yaml --show-managed-fields
```

#### 10 · ownerReferences｜记录依赖对象归谁管理

**通常由控制器写入。** 下面换成一个由 ReplicaSet 创建的 Pod。开头那个直接创建的独立 Pod 默认没有这层归属。

```yaml
metadata:
  ownerReferences:
    - apiVersion: apps/v1
      kind: ReplicaSet
      name: web-76b98d
      uid: "b761c612-9f57-4d7a-a4ae-4035ccb8b9f5"
      controller: true
```

这条引用指向具体的 ReplicaSet 实例，帮助控制器识别归属，也为级联垃圾回收提供依据。`controller: true` 标记负责控制它的属主。Deployment 管理的 Pod 通常先指向 ReplicaSet，再由 ReplicaSet 指向 Deployment。

Service 选中了这个 Pod，并不因此拥有它。删除 Service 通常会留下 Pod。

#### 11 · creationTimestamp｜确定对象实例何时创建

**服务端生成。** 例如 `creationTimestamp: "2026-12-09T10:00:00Z"`。如果应用在 10:15 UTC 才开始输出日志，可以结合调度事件、拉取镜像和容器启动时间解释中间的 15 分钟。

容器在 10:30 重启，原 Pod 的创建时间不变。排查启动耗时时不能把对象年龄当成进程运行时间。

#### 12 · deletionTimestamp｜让各方知道删除已经开始

**API 服务端处理删除请求时设置。** 例如 10:20:00 UTC 发起带 30 秒宽限期的 Pod 删除，返回对象中可能出现 `deletionTimestamp: "2026-12-09T10:20:30Z"`。

字段非空说明对象已进入删除流程。值表示预期删除时间，可能晚于请求时刻。控制器可据此开始清理。到了这个时间，对象仍可能因终结器等原因保留。

#### 13 · deletionGracePeriodSeconds｜记录这次删除采用的宽限期

**服务端根据删除请求等信息记录。** 假设 Pod 的 `spec.terminationGracePeriodSeconds` 是 30，这次请求指定 10 秒宽限期，删除中的对象可显示以下字段。

```yaml
metadata:
  deletionGracePeriodSeconds: 10
  deletionTimestamp: "2026-12-09T10:20:10Z"
```

前者在 spec 中给出平时的终止配置，metadata 中的值记录这一次删除采用的秒数。它不会逐秒递减，也不能证明进程已经退出。

#### 14 · finalizers｜给必要的外部清理留出确认步骤

**由负责清理的控制器等维护。** 假设一个自定义沙箱对象关联着外部临时存储，平台控制器预先写入以下标记。

```yaml
metadata:
  finalizers:
    - sandbox.example.com/storage-cleanup
```

用户删除沙箱后，控制器看到 `deletionTimestamp`，清理外部存储，确认完成后移除自己的标记。还有其他终结器时，对象继续保留。

终结器只是约定的键名，实际清理由对应程序执行。控制器故障时，即使宽限期已过，对象也可能卡在删除流程。两者分别解决“留多久”和“哪些清理仍待确认”。

#### 15 · selfLink｜旧版对象曾携带自身的 API 路径

**已弃用，系统不再填充。** 早期返回值可能包含 `selfLink: /api/v1/namespaces/lab/pods/lock-test`，方便客户端定位该资源。现在编写插件或控制器时，使用客户端库按资源类型、命名空间和名称访问对象，不依赖这个字段。

### 6. Spec 与 Status｜期望、观测和实际情况

假设 Deployment 的 `spec.replicas` 为 3，`status.replicas` 为 2，`status.availableReplicas` 为 1。你要求三个副本，控制器上次统计到两个，其中一个满足可用条件。这三个数字分别回答不同的问题。

控制器还要观察关联对象。例如 ReplicaSet 控制器会检查它管理的 Pod，再决定是否需要创建新 Pod。即便 Deployment 报告的数量暂时落后，新的 Pod 也可能已经创建。单看两个数字的差，推不出下一次操作。

### 7. 操作对象｜kubectl 与 API

`kubectl` 和程序中的客户端库都可以向 API Server 发送请求。以刚才的实验为例，下面三个只读命令分别查看实例、查找一组实例和核对字段定义。

```bash
kubectl get pod lock-test -n lab -o yaml
kubectl get pods -n lab -l app=lock-test
kubectl explain pod.spec.containers
```

创建、更新和删除也通过 API 进行。List 取得集合视图，Watch 从指定资源版本观察后续变化。控制器使用这些信息维护自己的观测视图，再执行调谐。收到变化通知和完成修正是两件事。

## 第二部分　Pod 怎样定义一个运行实例

### 8. 为什么需要 Pod

一个应用容器和一个为它准备网页的辅助容器，可能需要在同一节点运行并共享文件。Pod 将这些紧密协作的容器作为一个调度单元。它们通常共享网络命名空间，可以通过 localhost 通信，也能挂载同一个卷。各容器仍有各自的镜像、根文件系统和进程配置。

需要两个能独立替换的 Web 实例时，通常创建两个 Pod。把两个相同服务器放进同一 Pod，既无法独立调度，也可能争用同一个监听端口。

### 9. Pod 的完整外层结构

```text
Pod
├── apiVersion、kind                       TypeMeta
├── metadata                              ObjectMeta
├── spec                                  PodSpec
│   ├── securityContext                   PodSecurityContext
│   ├── volumes[]                         Volume
│   └── containers[]                      Container
│       ├── securityContext               SecurityContext
│       ├── resources                     ResourceRequirements
│       └── volumeMounts[]                VolumeMount
└── status                                PodStatus
    ├── conditions[]
    └── containerStatuses[]
```

下面用一个静态网页服务展开常用字段。每段 YAML 只展示当前层级，整份应用清单在第三部分。`[i]` 表示列表中的某一项。

### 10. PodSpec｜Pod.spec

下表用相对字段名。以 `nodeSelector` 为例，完整路径是 `Pod.spec.nodeSelector`。表中部分配置是可选变式。

| 字段 | 示例 | 解决的问题 |
| --- | --- | --- |
| `containers` | 示例中的 `server` | 定义持续提供服务的应用容器 |
| `initContainers` | 用 `prepare` 先将模板渲染到共享卷 | 普通初始化容器成功结束后再启动应用 |
| `restartPolicy` | `Always` | 应用容器退出时由节点侧重启。Deployment 模板使用这一策略 |
| `nodeSelector` | `{disk: ssd}` | 只选择具有指定标签的节点 |
| `affinity` | 用 Pod 反亲和性将 Web 副本分散到不同主机 | 两个副本本身不保证分布在两台机器 |
| `tolerations` | 容忍 `dedicated=web:NoSchedule` | 允许调度到带该污点的节点，不能保证一定选中它 |
| `serviceAccountName` | `web-reader` | 选择 Pod 使用的服务账号，具体权限由授权策略决定 |
| `automountServiceAccountToken` | `false` | 静态站点无需调用 API，关闭默认令牌挂载 |
| `imagePullSecrets` | `[{name: registry-key}]` | 为节点拉取私有镜像提供凭据 |
| `dnsPolicy` | `ClusterFirst` | 通过集群 DNS 解析服务名 |
| `terminationGracePeriodSeconds` | `30` | 终止时为退出和清理留出时间 |
| `runtimeClassName` | `sandbox` | 选择集群提供的一类运行环境 |

### 11. Container｜Pod.spec.containers[i]

```yaml
containers:
  - name: server
    image: busybox:1.36
    command: ["httpd"]
    args: ["-f", "-p", "8080", "-h", "/www"]
    ports:
      - name: http
        containerPort: 8080
```

例中 `image` 提供 BusyBox 工具，`command` 选择 httpd，`args` 传入参数。组合后的进程是 `httpd -f -p 8080 -h /www`。`-f` 让它留在前台，`-p` 指定监听端口，`-h` 指定网页目录。`ports[].containerPort` 只记录端口信息，真正监听的是进程。

| 字段 | 示例 | 存在的意义 |
| --- | --- | --- |
| `name` | `server` | 多容器 Pod 中可以用 `kubectl logs POD -c server` 选中它 |
| `imagePullPolicy` | `IfNotPresent` | 节点已有镜像时可复用，固定内容时可指定镜像摘要 |
| `workingDir` | `/www` | 确定进程解析相对路径的起点 |
| `env` | `[{name: REGION, value: east}]` | 直接传入应用读取的环境变量 |
| `envFrom` | `[{configMapRef: {name: web-env}}]` | 批量导入配置，已有进程的环境不会随配置自动刷新 |
| `startupProbe` | 每 5 秒检查一次，失败阈值 30 次 | 给慢启动应用留出启动时间，成功前暂缓存活和就绪检查 |
| `readinessProbe` | 每 5 秒请求 `/index.html` | 验证网页能否提供服务。失败影响就绪状态，不直接重启容器 |
| `livenessProbe` | 持续探测本地健康接口 `/live` | 达到失败阈值后终止容器，再依重启策略处理。应用需实际提供该接口 |

### 12. 进程身份与权限｜Pod 和容器各有一层 securityContext

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  runAsGroup: 10001
  fsGroup: 10001
  seccompProfile: {type: RuntimeDefault}
containers:
  - name: server
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: ["ALL"]}
```

以上是 PodSpec 片段。前四项属于 `spec.securityContext`，后三项属于 `spec.containers[i].securityContext`。

Pod 级配置提供共同设置，容器级配置针对单个容器。同名且允许覆盖的字段以容器级为准。例如 Pod 默认 UID 为 10001，某个容器可以指定 10002。`fsGroup` 作用于 Pod，不能放进单个容器。

| 字段 | 例中取值 | 具体作用 |
| --- | --- | --- |
| `runAsUser` / `runAsGroup` | 各为 `10001` | 指定初始进程的用户和主组，无需假定镜像中存在同名账号 |
| `runAsNonRoot` | `true` | 要求以非 root 启动。若最终选择 UID 0，启动检查会失败 |
| `fsGroup` | `10001` | 为进程补充组身份，在支持的卷上协助处理文件访问权限 |
| `seccompProfile.type` | `RuntimeDefault` | 使用运行时的默认系统调用过滤策略 |
| `allowPrivilegeEscalation` | `false` | 在本例 Linux 容器中限制通过执行新程序获得额外特权 |
| `capabilities.drop` | `["ALL"]` | 去掉默认 Linux 权能，示例进程监听高端口 |
| `readOnlyRootFilesystem` | `true` | 将容器根文件系统设为只读，需要写入的路径另外挂卷 |

回到 `su` 案例，初始进程的 UID、权能和资源限制是三个不同维度。能指定初始身份，不能由此推断后续切换用户时保留哪些权能。

### 13. 资源｜Pod.spec.containers[i].resources

```yaml
resources:
  requests: {cpu: 100m, memory: 32Mi}
  limits: {cpu: 500m, memory: 64Mi}
```

若创建两个相同的单容器 Pod，合计需要 `200m` CPU 和 `64Mi` 内存请求，不含额外开销。即便节点当前很空闲，也可能因已分配的请求过多而无法调度。

| 字段 | 值 | 运行含义 |
| --- | --- | --- |
| `requests.cpu` | `100m` | 请求 0.1 个 CPU 的计算量，不绑定具体核心 |
| `limits.cpu` | `500m` | 持续超过半个 CPU 的预算时可能被节流 |
| `requests.memory` | `32Mi` | 调度时计入内存需求，不表示进程已经使用这些内存 |
| `limits.memory` | `64Mi` | 内存压力下超限可能导致 OOM 终止，需结合终止状态确认 |

`RLIMIT_MEMLOCK` 限制进程可锁定的内存量。提高容器 `limits.memory` 并不会自动提高这个进程限制。

### 14. 存储｜Pod.spec.volumes 与容器的 volumeMounts

```yaml
volumes:
  - name: scratch
    emptyDir: {sizeLimit: 32Mi}
  - name: site
    configMap: {name: web-site}
containers:
  - name: server
    volumeMounts:
      - {name: scratch, mountPath: /tmp}
      - {name: site, mountPath: /www, readOnly: true}
```

Pod 的 `volumes` 声明存储来源，容器的 `volumeMounts` 用相同 `name` 引用它。`mountPath` 决定容器内的路径，`readOnly` 决定这个挂载是否只读。同一个卷可以被不同容器挂到不同路径。

- `scratch` 使用 `emptyDir`。同一 Pod 内容器重启后临时文件还在，Pod 被替换后新实例得到新的目录。`sizeLimit: 32Mi` 给出容量限制，不预留磁盘空间。
- `site` 使用 `configMap.name: web-site`。键 `index.html` 成为文件名。若整个必需的 ConfigMap 缺失，卷准备可能失败。若对象存在但缺少首页，进程可能运行而就绪探针失败。
- 需要跨 Pod 保留数据时，可改用 `persistentVolumeClaim: {claimName: web-data}`。两个副本要并发访问同一卷，还需核对存储后端和访问模式。

### 15. PodStatus 与生命周期

一个 Pod 创建后通常先处于 `Pending`，等待调度或准备容器。进入 `Running` 后仍可能未就绪。对运行至完成的任务，全部容器成功结束且不再重启时，Pod 可进入 `Succeeded`。存在失败且不再重启时，可能进入 `Failed`。无法取得状态时还可能出现 `Unknown`。

容器重启可以发生在同一个 Pod 内。替代 Pod 则有新的 UID，并重新参与调度。`CrashLoopBackOff` 是常见的容器重启退避提示，不属于 Pod 的 phase 枚举。

下面是一份精简的状态示例。容器已经运行，网页检查仍然失败。

```yaml
status:
  phase: Running
  hostIP: 192.0.2.10
  podIP: 10.244.1.8
  conditions:
    - {type: PodScheduled, status: "True"}
    - {type: Ready, status: "False", reason: ContainersNotReady}
  containerStatuses:
    - name: server
      ready: false
      restartCount: 1
      state:
        running: {startedAt: "2026-12-16T01:02:00Z"}
      lastState:
        terminated: {reason: Error, exitCode: 1}
```

`phase` 给出粗粒度阶段。`conditions` 把已调度和已就绪分开。`hostIP` 是宿主节点地址，`podIP` 是实例地址。`containerStatuses` 按容器列出现场，`state` 看当前，`lastState` 看上次终止，`restartCount` 表示记录到的重启次数。上次退出码 1 不能证明这次未就绪的原因。要结合探针事件、当前日志和上一次容器日志分别排查。

## 第三部分　从一个 Pod 到一组可访问的实例

### 工作负载对象怎样管理 Pod

| 对象 | 适合的需求 | 与 Pod 的关系 |
| --- | --- | --- |
| ReplicaSet | 持续维持两个同类实例 | 根据模板补齐副本 |
| Deployment | 把 Web 应用从旧版逐步替换到新版 | 通过调整新旧 ReplicaSet 的规模推进发布 |
| StatefulSet | 每个数据库成员需要稳定的编号和存储身份 | 替代 Pod 可复用逻辑身份，但仍有新的 UID |
| DaemonSet | 在每个符合条件的节点运行日志采集器 | 节点集合决定应运行哪些 Pod |
| Job | 完成一次数据转换 | 跟踪成功完成次数，按策略重试失败任务 |

### DeploymentSpec｜模板与副本策略

以一个运行两个副本的 Web 应用为例。这里有两种关系，读 YAML 时很容易把它们混在一起。

- **配置的嵌套关系**　Deployment 里面有一份 Pod 模板。模板里描述了容器、进程身份和挂载。
- **集群中的管理关系**　Deployment 控制器管理 ReplicaSet，ReplicaSet 控制器依据模板创建独立的 Pod。每个 Pod 有自己的名字、UID 和运行状态。

先看去掉可选配置的结构。标注的 DeploymentSpec、PodTemplateSpec 和 PodSpec 是不同的数据结构。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:                       # Deployment 自身的 ObjectMeta
  name: web
  namespace: lab
spec:                           # DeploymentSpec
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:                     # PodTemplateSpec
    metadata:                   # 新 Pod 要带的元数据
      labels: {app: web}
    spec:                       # PodSpec
      containers:
        - name: server          # Container
          image: busybox:1.36
          command: ["httpd"]
          args: ["-f", "-p", "8080", "-h", "/www"]
```

这段用来识别层级。网页目录的挂载和其他配置见本部分末尾的完整示例。

| 从 Deployment 根开始读 | 例子 | 修改后影响什么 |
| --- | --- | --- |
| `metadata.name` | `web` | 标识这份 Deployment。新 Pod 会有各自的名字 |
| `spec.replicas` | `2` | 调整实例数量。只改数量不会触发新版本发布 |
| `spec.selector.matchLabels` | `app: web` | 确定要匹配的 Pod 集合。必须与模板标签匹配，创建后不能直接改此选择器 |
| `spec.template.metadata.labels` | `app: web` | 每个新 Pod 都带上这个标签，Service 也可以用它选择后端 |
| `spec.template.spec.containers[0].image` | `busybox:1.36` | 改变第一个容器的镜像，模板变化会触发新一轮发布 |

### 更新策略属于 Deployment 的 spec.strategy

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate: {maxSurge: 1, maxUnavailable: 0}
```

上面是 DeploymentSpec 内部的片段。`spec.strategy.type` 选择滚动更新。`spec.strategy.rollingUpdate.maxSurge: 1` 允许更新期间额外安排一个副本。`spec.strategy.rollingUpdate.maxUnavailable: 0` 要求更新控制器维持目标可用数。

例如两个旧副本都可用时，可以先创建一个新副本。如果新副本始终未就绪，控制器会保留两个旧副本，发布就停在这里。其他故障仍可能导致旧副本失效。

同一项配置，写在 Deployment 和直接写在 Pod 中，路径前缀不同。

| 设置目标 | Deployment 清单 | Pod 清单 |
| --- | --- | --- |
| 给 Pod 加注解 | `spec.template.metadata.annotations` | `metadata.annotations` |
| 选运行时 | `spec.template.spec.runtimeClassName` | `spec.runtimeClassName` |
| 设置默认 UID | `spec.template.spec.securityContext.runAsUser` | `spec.securityContext.runAsUser` |
| 设置第一个容器的镜像 | `spec.template.spec.containers[0].image` | `spec.containers[0].image` |

例如，NRI 插件需要从 Pod 读取注解。写在 Deployment 顶层 `metadata.annotations` 的值默认不会自动复制到 Pod。排查时先读实际 Pod，再核对上游模板。

### Service｜稳定入口与后端选择

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: lab
spec:
  selector: {app: web}
  ports:
    - {port: 80, targetPort: http}
```

这里的 Service 省略 `type`，默认是 `ClusterIP`。通常由系统分配 `clusterIP`。同一命名空间的客户端访问 `http://web/`，使用 Service 的 `port: 80`。`targetPort: http` 指向后端 Pod 中名为 `http` 的端口，即 8080。

`selector: {app: web}` 选中本命名空间下符合标签的 Pod。EndpointSlice 记录端点地址和就绪条件，数据平面据此转发。默认情况下，未就绪的普通后端不会接收常规新流量。Service 与 Deployment 同名只是为了阅读方便，真正关联它们的是模板标签与选择条件。

**一个字段就能改变排障方向。** 如果把探针路径写成不存在的 `/missing.html`，两个进程都可能 Running，Deployment 可用副本仍为零。先看 Pod 的 Ready 条件和探针事件，再看 EndpointSlice 的就绪信息。此时重新调度 Pod 也会重复同一错误，因为错误路径保存在模板里。

需要按域名或路径把集群外的 HTTP 请求引向 Web 服务时，可用 Ingress 描述规则，例如把 `/docs` 路由到 `web` 的 80 端口。实际接收请求和执行规则需要对应的 Ingress 控制器。

### 配置和存储｜哪些内容跟着 Pod 一起消失

网站首页用 ConfigMap 保存，访问后端的凭据可引用 Secret。两者都能作为文件或环境变量交付。环境变量不会随源对象自动刷新。卷投射更新需要时间，应用也要重新读取文件。Secret 还需配合授权和存储保护。

临时文件可用 emptyDir。若上传文件要跨实例保留，Pod 可以引用 PVC。PVC 声明容量和访问模式等需求，PV 表示可供绑定的存储。需要动态供给时，StorageClass 描述由哪种供给器按什么参数创建存储。

### 资源和权限｜能否创建、放在哪里、能做什么

- ResourceQuota 可以限定整个命名空间的 CPU 请求总量。LimitRange 可以给单个容器补默认值或限定范围。准入通过后，调度器再根据 Node 的可分配资源与已有请求等条件选择节点。
- ServiceAccount 表示应用访问 API 时使用的身份。Role 描述某命名空间内允许的动作，RoleBinding 将权限授给具体身份。例如允许读取 ConfigMap，不代表容器进程变成 Linux root。

### RuntimeClass｜Pod 引用的独立对象

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: sandbox
handler: sandbox-vm
overhead:
  podFixed: {cpu: 50m, memory: 64Mi}
scheduling:
  nodeSelector: {sandbox-ready: "true"}
```

这是独立的集群级对象。Pod 用 `runtimeClassName: sandbox` 引用它。`handler` 选择节点 CRI 已配置的处理程序，创建对象不会安装运行时。`scheduling.nodeSelector` 限定支持它的节点，`overhead.podFixed` 让调度核算包含每个沙箱的额外开销。若 Web 示例采用此类，每个 Pod 的请求加开销变成 150m CPU、96Mi 内存。

### 扩展 API｜CRD 与自定义资源

如果平台需要让用户独立创建、查询和删除沙箱，可以通过 CRD 定义 Sandbox 类型，再创建名为 `dev-a` 的自定义资源。CRD 提供 API 和结构定义。真正创建执行环境、更新状态和清理资源，需要配套控制器或其他实现。

### 完整示例｜配置、发布和访问

以下三个对象共用已有的 `lab` 命名空间。ConfigMap 的 `index.html` 被挂到 `/www/index.html`，就绪探针请求这个文件。Service 的 `targetPort` 与容器端口名对应。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-site
  namespace: lab
data:
  index.html: "<h1>Hello from web</h1>"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: lab
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}
  template:
    metadata:
      labels: {app: web}
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: server
          image: busybox:1.36
          command: ["httpd"]
          args: ["-f", "-p", "8080", "-h", "/www"]
          ports:
            - name: http
              containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: ["ALL"]}
          resources:
            requests: {cpu: 100m, memory: 32Mi}
            limits: {cpu: 500m, memory: 64Mi}
          volumeMounts:
            - {name: scratch, mountPath: /tmp}
            - {name: site, mountPath: /www, readOnly: true}
          readinessProbe:
            httpGet: {path: /index.html, port: http}
            periodSeconds: 5
      volumes:
        - name: scratch
          emptyDir: {sizeLimit: 32Mi}
        - name: site
          configMap: {name: web-site}
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: lab
spec:
  selector: {app: web}
  ports:
    - {port: 80, targetPort: http}
```

## 第四部分　从 PodSpec 到 Linux 进程

### 配置如何逐层生效

以 Linux 节点使用 containerd 和 runc 为例。沿着 `runAsUser: 10001` 追踪一次，能看清各层分工。

| 层次 | 这一层发生了什么 |
| --- | --- |
| Kubernetes API | 模板中的配置进入实际 Pod。排查时先读这个 Pod，确认准入处理后的值 |
| kubelet 与 CRI | kubelet 综合 Pod 和容器级安全设置，通过 CRI 向运行时传递容器配置。CRI 是双方通信的接口 |
| containerd 与 OCI | containerd 的 CRI 实现结合请求、镜像和运行时配置生成 OCI 运行规约。此例中初始进程 UID 对应 `process.user.uid` |
| OCI 运行时与 Linux | runc 按规约创建进程。检查目标进程的 `/proc/<pid>/status` 中的 `Uid` 字段，区分实际与有效身份 |

字段不一定逐级原样传递。例如副本数由控制器处理，Service 端口由网络实现处理，它们都无需成为 OCI 进程参数。

### 原生字段到哪里为止，NRI 从哪里介入

若需求是指定初始 UID，原生字段已经能表达。若要求按 Pod 调整 `RLIMIT_MEMLOCK`，标准 PodSpec 没有对应的通用 rlimit 字段。此前实验使用自定义注解传递意图，由运行时通过 NRI 在容器创建阶段调用插件，插件提出资源限制调整，运行时将调整落实到容器配置。

NRI 是运行时扩展接口。能否完成某项调整，取决于部署的运行时、插件协议版本、回调阶段和允许修改的字段。即使初始配置正确，`su` 等程序仍可能改变后续进程的凭据。验收应落在用户实际执行操作的那个进程上。

### 回看一次真实需求

[切换用户后的内存锁定实验](../05-每日笔记与日记/sessions/2026-12-09/1842_nri_memlock_and_setpriv_runtime.md) · [容器实例运行环境需求的三层决策方法](./容器实例运行环境需求的三层决策方法.md)

面对“配置写了，为什么没生效”，可以先沿对象核对四件事。

1. 用 `namespace + name` 找到目标 Pod，用 `uid` 确认它就是本次实验实例。
2. 读取实际 Pod 的 `annotations`，确认约定已经传到 Pod，尤其注意 Deployment 模板层级。
3. 对照容器创建时刻和插件日志，确认插件处理的是这个 Pod 的这次容器创建。
4. 在切换身份后的目标进程中验证限制和实际操作。前面三项说明配置如何传递，最后一项才能回答用户需求是否满足。

## 官方参考

- [官方对象概念](https://kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/)
- [官方 Deployment API](https://kubernetes.io/docs/reference/kubernetes-api/apps/deployment-v1/)
- [官方 Pod API，含容器、安全、存储和状态字段](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/)
- [官方 RuntimeClass API](https://kubernetes.io/docs/reference/kubernetes-api/node/runtime-class-v1/)
- [官方 Service API](https://kubernetes.io/docs/reference/kubernetes-api/core/service-v1/)
- [Kubernetes v1.37 ObjectMeta API 参考](https://kubernetes.io/docs/reference/kubernetes-api/common-definitions/object-meta/)
- [对象名称和 ID](https://kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/names/) · [名字空间](https://kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/namespaces/)
- [标签和选择算符](https://kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/labels/) · [注解](https://kubernetes.io/zh-cn/docs/concepts/overview/working-with-objects/annotations/)
- [API 概念](https://kubernetes.io/docs/reference/using-api/api-concepts/) · [服务端应用](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [属主与附属](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/) · [终结器](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)
- [Kubernetes API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)
- [容器运行时接口 CRI](https://kubernetes.io/docs/concepts/containers/cri/)
- [containerd NRI 项目](https://github.com/containerd/nri)
