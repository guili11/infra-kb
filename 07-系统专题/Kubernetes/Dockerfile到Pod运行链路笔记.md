# 从 Dockerfile 构建到最终运行 Pod 的链路笔记

## 1. 端到端全路径总览

```text
【构建与分发（开发机 / CI）】
Dockerfile + Build Context
  └─▶ docker build (逐行执行 RUN/COPY 生成只读 Layers + 镜像 Config JSON)
        └─▶ docker push (打不可变 Tag，推入私有仓库如 registry.example.com)

【调度与运行（KCE / K8s 集群节点）】
提交 Pod / Deployment YAML → API Server → Scheduler 选中 Worker 节点
  └─▶ kubelet 调 CRI (PullImage) 从私有仓库拉取只读层并解包为 Snapshot
        └─▶ CreateContainer：OverlayFS 叠出可写层 + 结合镜像 Config 生成 OCI config.json
              └─▶ StartContainer：shim 调 runc 拉起进程，执行 Dockerfile 中的 ENTRYPOINT / CMD
```

---

## 2. 看懂 Dockerfile 的 6 个核心关键词

1. **`FROM`（地基是谁）**
   - 指定基础镜像（如 `python:3.13-slim-bookworm`），或继承另一个已构建好的预置镜像（如 `user-base` 继承 `code` / `aio`）。
2. **`RUN`（构建期执行安装）**
   - 在**打包镜像阶段**执行的命令，结果会固化成只读层（Layer）。
   - 常见两类包管理器：
     - **`apt-get install`**：操作系统级包管理器，装系统工具和底层 C 库（如 `curl`、`tini`、`ca-certificates`），需在**同一条 `RUN`** 末尾执行 `rm -rf /var/lib/apt/lists/*` 清缓存减体积。
     - **`pip install`**：Python 语言级包管理器，装 Python 依赖库（如 `ksadk`、`fastapi`），配合 `PIP_NO_CACHE_DIR=1` 避免残留缓存。
   - 也常用于建好分权用户（如 `useradd -m -u 1000 user`）。
3. **`COPY`（注入宿主机文件）**
   - 把 Build Context（构建上下文）里的程序、脚本、配置拷进镜像（如 `envd`、`server/`、`entrypoint.sh`）。
   - 推荐直接用 `COPY --chown=... --chmod=...`，避免另开 `RUN chmod/chown` 触发写时复制导致体积翻倍。
4. **`ENV` / `WORKDIR`（默认环境与工作目录）**
   - `ENV` 设置默认环境变量（如 `PYTHONUNBUFFERED=1` 保证日志实时输出，`SANDBOX_APP_USER=user`）。
   - `WORKDIR` 指定进入容器后的默认当前目录（如 `/home/user`）。
5. **`EXPOSE` / `HEALTHCHECK`（端口声明与就绪探测）**
   - `EXPOSE` 声明容器内服务监听的端口（如 `49983` `envd`、`49999` Code Interpreter），起文档与元数据声明作用。
   - `HEALTHCHECK` 定义容器内健康检查脚本与启动宽限期（`--start-period`）。
6. **`USER` + `ENTRYPOINT` / `CMD`（运行期谁来启动什么）**
   - 决定容器拉起那一刻**用什么用户身份**、**执行哪个入口进程**。
   - 在沙箱底座中，通常保留 `USER root` + 单元素 `ENTRYPOINT ["/usr/local/bin/sandbox-entrypoint.sh"]`（兼容 KCI），再由入口脚本内部通过 `tini` 接管 `PID 1`、拉起 `envd`，并用 `setpriv` 降权到 `user` 运行用户 `CMD`。

---

## 3. 补充要点（衔接容器运行时）

- **分清“构建期”与“运行期”**：`FROM / RUN / COPY` 发生在开发机或 CI 的 `docker build` 阶段，产出静态镜像；`ENTRYPOINT / CMD` 才是在 K8s 节点上由 `shim → runc` 拉起进程时真正执行的动作。
- **镜像 Config JSON 是运行时的默认值来源**：Dockerfile 里的 `ENV`、`WORKDIR`、`USER`、`ENTRYPOINT`、`CMD` 都会写进镜像元数据（Config JSON）。节点上 `containerd` 执行 `CreateContainer` 时，会读取这份元数据并结合 K8s PodSpec 拼装出最终的 OCI `config.json`（若 Pod YAML 里写了 `command`/`args`/`env`，会覆盖镜像里的默认值）。
- **层缓存与不可变 Tag**：编写 Dockerfile 遵循“**变化少的放前面（系统包/语言依赖），常改的放后面（业务代码/脚本）**”以复用构建缓存；推送仓库时使用不可变版本号 Tag（避免覆盖 `:latest`），防止节点本地缓存旧镜像。
