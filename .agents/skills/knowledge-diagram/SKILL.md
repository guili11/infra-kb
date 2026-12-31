---
name: knowledge-diagram
description: >-
  Convert technical discussions, execution flows, system architectures, state
  transitions, and low-level mechanisms into clear, accurate, maintainable
  technical diagrams embedded in Markdown for infra-kb. Use when organizing a
  technical note, summarizing a technical discussion, explaining a complex
  execution path, mapping system architecture, or illustrating kernel, storage,
  network, container, or virtualization mechanisms.
---

# knowledge-diagram

面向 `infra-kb` 的通用技术知识可视化 Skill：将技术讨论、逻辑流程、系统架构与底层执行机制转化为**准确、简洁、可维护**的技术示意图，并嵌入 Markdown 文档。

> **定位原则**：这是面向技术知识表达的可视化规范，不是机械的“每文必配图”生成器。如果纯文字已经足够清晰，无需强行配图。

---

## 一、支持的图形技术与选型

| 优先级 | 工具 | 适用场景 | 源文件与交付形式 |
|---|---|---|---|
| 1（默认首选） | **Mermaid** | 业务/逻辑流程、技术执行链路、时序图、状态机、系统关系、简单架构、数据流转 | 直接嵌入 Markdown 原生 ```` ```mermaid ```` 代码块；优先兼容 GitHub Markdown |
| 2 | **D2** | 多组件系统架构、多层级技术体系、复杂依赖关系、Host / Guest 架构、多模块资源关系 | 保留 `.d2` 源文件 + 导出 `.svg`，Markdown 使用相对路径引用 SVG |
| 3 | **Excalidraw** | 内核工作机制、内存布局、存储映射、虚拟化设备关系等需要空间位置表达的原理 | 保留 `.excalidraw` 源文件 + 导出 `.svg`，Markdown 使用相对路径引用 SVG |
| 4（结构化卡片 / 兜底） | **SVG** | 特性对比卡片、能力全景、需求概览（无外部工具依赖且需精致分栏排版），或前三种方案无法满足时 | 直接编写可编辑 `.svg` 源码，Markdown 使用相对路径引用 |

> **工具边界**：需要 D2 或 Excalidraw 时，先检查本地是否已安装对应 CLI；若未安装，**不要擅自安装大型依赖或搭建额外服务**，先提供源码或询问用户是否需要安装。

---

## 二、标准五步工作流程

### 第一步：理解内容（禁止按关键词机械绘图）
通读待整理内容，明确提取以下要素：
- 参与者和核心组件
- 组件间的控制流、数据流与依赖关系
- 执行顺序与条件分支
- 状态变化与异常/回退路径
- 关键底层机制

### 第二步：确定表达方式
按表达目标匹配图形类型（同一文档可包含多张小图，禁止把所有信息硬塞进一张大图）：

| 表达目标 | 推荐图形 |
|---|---|
| 先后执行的步骤与分支 | Flowchart（Mermaid `flowchart TD` / `LR`） |
| 多组件跨边界调用过程 | Sequence Diagram（Mermaid `sequenceDiagram`） |
| 生命周期与状态变化 | State Diagram（Mermaid `stateDiagram-v2`） |
| 简单系统关系与数据流 | Flowchart / Architecture（Mermaid） |
| 多层系统架构与复杂依赖 | D2（导出 SVG） |
| 内存/磁盘布局、空间映射 | Excalidraw（导出 SVG） |
| 特性对比、能力全景、需求概览 | 结构化卡片 **SVG**（零依赖、分栏清晰） |

> **禁止“伪流程图”**：当表达目标是静态特性差异（如高低频对比）或能力边界时，**不要用带序号和连线的 `flowchart` / `sequenceDiagram` 硬凑**，直接用卡片式 SVG 表达结构与对比。

### 第三步：生成图形
1. 默认直接生成 Mermaid。
2. 复杂流程拆分为多层或独立小图，控制单图节点数量，确保一眼可读。
3. 使用 D2 / Excalidraw 时，先检测本地 CLI；未安装时只输出源文件源码或询问用户。

### 第四步：嵌入 Markdown
- **Mermaid**：直接使用原生 ```` ```mermaid ```` 代码块。
- **D2 / Excalidraw**：使用相对路径引用导出的 SVG（如 `![系统架构](./diagrams/architecture.svg)`），确保在 GitHub 与本地工作区均能正常渲染。

### 第五步：质量与安全自检（交付前必查）
每张图生成或修改后，逐项核对：
1. 是否忠实于原始技术内容？是否存在未经证实的推断？（不确定处明确标注，禁止编造）
2. 执行顺序、控制流与数据流是否准确、未混淆？
3. 是否遗漏关键组件或异常路径？
4. 节点命名与术语是否与正文一致？
5. 图形是否清晰易读，未过度堆砌文字或颜色？
6. Markdown 语法、代码块或相对路径引用是否有效？
7. 源文件（`.d2` / `.excalidraw`）与导出 SVG 是否均已成对保存？
8. **公共知识库脱敏检查**（遵循 `infra-kb/AGENTS.md`）：确认图中与正文不含内部域名、私有 IP、集群拓扑细节、凭证、租户/账号 ID 或原始工作日志。

---

## 三、视觉表达规范

1. **工程化简洁表达**：避免过度装饰，不使用花哨配色和大量 Emoji。
2. **明确流向与语义**：关键路径用清晰的方向箭头；区分正常路径与异常/超时路径（如实线 vs 虚线）。
3. **层次分明**：复杂系统按层次或阶段拆分；图中只放必要标签，详细解释放在 Markdown 正文。
4. **GitHub 兼容性**：Mermaid 中含括号、冒号等特殊字符的节点标签使用双引号包裹（如 `A["控制面 (Control Plane)"]`），避免在节点文本中使用 HTML 标签。

---

## 四、维护原则

1. 修改已有图时，**优先修改源文件**（`.d2` / `.excalidraw` / Mermaid 源码），再重新导出 SVG，不要只覆盖图片。
2. 保持图形与正文同步，避免同一文档重复创建表达相同内容的图。
3. 不删除用户已有的图形资产；所有文件引用均使用相对路径。
4. 不主动执行 `git commit` 或 `git push`。
