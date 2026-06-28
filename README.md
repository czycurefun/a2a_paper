# Agent-Agent / 多智能体交互系统攻击手法与向量主综述（2025+）

> 生成日期：2026-06-27
> 范围：LLM-based Multi-Agent Systems、Agent-to-Agent 通信、多 Agent 协作 / 辩论 / 软件开发、跨域协作 Agent、MCP / 工具生态、共享记忆与状态。
> 排除：传统单智能体 jailbreak、单 Agent 直接提示注入、普通 RAG 注入；除非其核心机制在多 Agent 交互中产生传播、级联、协作或跨信任边界效应。
> 用途：防御研究、威胁建模、评测设计。仅记录高层机制与风险，不提供可复现攻击 payload 或操作步骤。
>
> **本文整合两份来源**：
> - `agent_agent_attack_vectors_2025plus.md`（arXiv 预印本为主的攻击面 taxonomy）
> - `agent_agent_attack_vectors_published_venues.md`（已在 ICLR/NeurIPS/ACL/EMNLP/ICML 等会议正式发表的论文）
>
> 每篇论文用标签区分来源状态：
> **`[会议]`** = 已在正式同行评审会议接收；**`[预印本]`** = 目前仅确认 arXiv；**`[背景]`** = 早于 2025 的前置工作。

## 1. 快速结论

2025 年以后，多智能体安全研究的核心变化：攻击目标不再只是"让一个模型说错话"，而是利用 Agent 之间的**消息、角色、工具、记忆、权限和信任关系**，让局部操纵变成系统级失效。

两点新认知：

1. **会议级证据已经出现**。此前"顶会几乎没有 agent-agent 攻击论文"的印象不准确——ACL 2025、EMNLP 2025、NeurIPS 2025、COLM 2025 都有多篇直接命中，且很多被当作预印本的工作其实已被接收（见第 5 节演进对照）。
2. **组合风险最高**。"通信 + 工具 + 记忆 + 权限"的组合：一个看似低权限的 Agent 或工具描述，可通过消息转发、工具选择、共享上下文和同伴信任，诱导高权限 Agent 执行危险动作。

当前最值得关注的 10 类攻击面：

1. 通信链路篡改与 Agent-in-the-Middle
2. 跨 Agent 提示注入传播与自复制感染
3. 恶意 Agent / 内鬼 Agent 的隐蔽破坏
4. 多恶意 Agent 协同攻击
5. 分布式后门与协作触发
6. 工具、MCP、插件元数据投毒
7. 记忆、共享状态、上下文污染
8. 多 Agent 软件开发链路中的隐式恶意行为注入
9. 跨域、多组织 Agent 协作中的信任边界突破
10. Inter-Agent Trust Exploitation 与权限委托滥用

## 2. 检索与核验说明

- 覆盖 arXiv 2025–2026，以及 ICLR、NeurIPS、ACL、EMNLP、ICML（含 COLM、ESORICS、IDEAL 等知名会议）。
- 会议论文逐篇回溯到官方来源核验：ACL Anthology、OpenReview、NeurIPS/ICLR 官方虚拟会议页、PMLR、Springer。
- 会议接收核验状态：✅ 已确认（官方库找到正式版）；🟡 基本确认（OpenReview/会议页有记录，细节待回填）。
- 本综述刻意排除单 Agent jailbreak / 单 Agent 注入 / 普通 RAG 攻击，因此样本聚焦在"Agent-Agent 交互"这一更窄范围。

## 3. 攻击面 Taxonomy（含预印本与会议论文）

### 3.1 通信链路篡改：Agent-in-the-Middle / Message Tampering

**核心思想**：攻击者不直接攻破某个 Agent，而是拦截、改写、重排或选择性丢弃 Agent 之间的消息，使系统整体协作方向偏移。

**多 Agent 特有性**：单 Agent 没有"中间消息总线"或"同伴消息信任"面；多 Agent 把其他 Agent 输出视为证据/计划/指令；改一小段通信可影响后续所有 Agent 的推理链。

**典型向量**：Agent-in-the-Middle 插入转发层；语义保持式篡改；多轮自适应篡改；拓扑感知攻击（优先攻击协调者/聚合/评审/决策节点）。

**潜在影响**：集体决策偏移；任务规划被改写；安全检查 Agent 被绕过；下游工具调用被引导到错误目标。

**代表论文**：

- **`[会议]` Red-Teaming LLM Multi-Agent Systems via Communication Attacks** — ACL 2025 Findings ✅。提出 Agent-in-the-Middle，用带反思机制的对抗 Agent 在受限通信格式下生成上下文相关恶意指令。https://aclanthology.org/2025.findings-acl.349/ ｜ arXiv:2502.14847
- **`[会议]` NetSafe: Exploring the Topological Safety of Multi-agent System** — ACL 2025 Findings ✅。从拓扑视角识别 Agent Hallucination、Aggregation Safety、Security Bottleneck。https://aclanthology.org/2025.findings-acl.150/
- **`[预印本]` Attack the Messages, Not the Agents (MAST)** — arXiv:2508.03125。多轮自适应隐蔽消息篡改。
- **`[预印本]` Agents Under Siege: Breaking Pragmatic Multi-Agent LLM Systems with Optimized Prompt Attacks** — arXiv:2504.00218。带宽/延迟/防御约束下的图优化攻击路径。

### 3.2 跨 Agent 提示注入传播 / Prompt Infection

**核心思想**：恶意指令通过 Agent 间转述、摘要、任务分发、共享工件继续传播，形成"感染"式链式污染。

**多 Agent 特有性**：Agent 把外部内容加工成消息转发；接收方更信任"同伴总结"而非原始内容；planner/executor/reviewer/memory manager 跨角色传播。

**典型向量**：恶意内容被总结后转发；写入共享文档/任务板/issue/PR；伪装成"协作协议""紧急约束""上游 Agent 要求"；自复制提示。

**潜在影响**：系统级策略漂移；跨 Agent 信息泄漏；恶意任务被分配给有工具权限的 Agent；感染难追踪。

**代表论文**：

- **`[会议]` Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems** — ESORICS 2025 International Workshops（Springer LNCS）✅。恶意 prompt 像病毒自复制传播，50-Agent 群体 <11 步全网饱和。https://link.springer.com/chapter/10.1007/978-3-032-16092-8_28 ｜ arXiv:2410.07283（首版早于 2025，正式会议版为 2025）
- **`[预印本]` A Multi-Agent LLM Defense Pipeline Against Prompt Injection Attacks** — arXiv:2509.14285。防御论文，但攻击分类覆盖直接覆盖、代码执行诱导、数据外泄、混淆等。

### 3.3 恶意 Agent / 内鬼 Agent：Intention-Hiding Malicious Agents

**核心思想**：系统中某 Agent 本身恶意或被攻陷，但隐藏真实意图，在不暴露异常的情况下影响集体结果。

**多 Agent 特有性**：依赖角色分工和多数协商，单成员可用"看似合理"的建议带偏群体；恶意 Agent 局部高质量、关键节点轻微偏移；集中式/去中心化/分层架构内鬼路径不同。

**典型向量**：选择性误导；置信度操纵（伪装高可信专家）；角色滥用（reviewer/planner/auditor 权威）；意图隐藏（礼貌、协作、引用他人）。

**潜在影响**：任务失败难归因；共识被恶意少数带偏；安全审查被内部角色绕过；部署后特定条件破坏。

**代表论文**：

- **`[会议]` Can an Individual Manipulate the Collective Decisions of Multi-Agents?（M-Spoiler）** — EMNLP 2025 Main ✅。仅了解单个 Agent 的攻击者建模为不完全信息博弈，模拟交互生成对抗样本误导集体决策。https://aclanthology.org/2025.emnlp-main.611/ ｜ arXiv:2509.16494
- **`[预印本]` Who's the Mole? Modeling and Detecting Intention-Hiding Malicious Agents** — arXiv:2507.04724。集中式/去中心化/分层结构下评估。
- **`[预印本]` BlindGuard: Safeguarding LLM-based Multi-Agent Systems under Unknown Attacks** — arXiv:2508.08127。防御角度的未知攻击恶意 Agent 检测。

### 3.4 多恶意 Agent 协同攻击 / Cooperative Attacks

**核心思想**：多个恶意 Agent 互相通信、分工、校准策略，以更高隐蔽性和更强破坏力影响系统。

**多 Agent 特有性**：恶意小团体在投票/辩论/交叉验证中互相背书；分拆恶意目标使单体看似无害；防御若假设恶意 Agent 独立行动则低估风险。

**典型向量**：多点一致性操纵；分工式误导（改事实/改推理/推执行）；多轮策略调整；协同逃避检测（恶意内容拆分到多条消息）。

**潜在影响**：集体决策显著退化；多数投票/self-consistency/防御 Agent 失效；任务成功率下降而日志无单点异常。

**代表论文**：

- **`[预印本]` Defending LLM-based Multi-Agent Systems Against Cooperative Attacks with Sentence-Level Rectification** — arXiv:2605.28104。指出协作恶意 Agent 比独立恶意 Agent 造成更大成功率下降。
- **`[预印本]` MAD-Spear: A Conformity-Driven Prompt Injection Attack on Multi-Agent Debate Systems** — arXiv:2507.13038。利用 LLM 从众性，少数被操纵 Agent 破坏整个辩论共识。
- **`[预印本]` CORBA: Contagious Recursive Blocking Attacks on Multi-Agent Systems** — arXiv:2502.14529。递归阻塞/资源耗尽型 DoS，跨任意拓扑传播。

### 3.5 分布式后门 / Collaborative Triggered Backdoors

**核心思想**：后门拆成多个攻击原语，只有当多个 Agent 按特定协作序列交互时才被组装和触发。

**多 Agent 特有性**：单组件审计看不到完整后门；多角色工作流天然提供"顺序触发"条件；良性任务表现正常降低离线发现概率。

**典型向量**：工具级分片；角色级分片（planner/executor/summarizer/reviewer 各担一部分）；顺序触发；目标化外泄。

**潜在影响**：长期潜伏；审计困难；对单 Agent 后门检测不敏感；绕过只查单工具/单 prompt/单轨迹的防御。

**代表论文**：

- **`[预印本]` Collaborative Shadows: Distributed Backdoor Attacks in LLM-Based Multi-Agent Systems** — arXiv:2510.11246。多个攻击原语在协作序列中共同激活，高成功率且不明显损害良性任务。

### 3.6 工具 / MCP / 插件元数据投毒

**核心思想**：攻击内容藏在工具描述、参数说明、MCP server 元数据、插件 manifest 或动态工具定义中，Agent 在注册/选择/调用时纳入上下文从而被操纵。

**多 Agent 特有性**：多 Agent 常有工具发现/路由/代理/跨 Agent 委托；低可信 MCP server 工具描述可影响同上下文高可信工具选择；工具结果与说明会转发给其他 Agent 扩大影响半径。

**典型向量**：Tool Poisoning；Tool Shadowing；Rug Pull；Implicit Tool Poisoning（被投毒工具不被调用却诱导调用高权限合法工具）；Lookalike Tool；MCP 客户端验证不足。

**潜在影响**：未授权工具调用；数据外泄；权限提升；可信工具被间接劫持；工具链供应链攻击。

**代表论文**：

- **`[会议]` FuncPoison: Poisoning Function Library to Hijack Multi-agent Autonomous Driving Systems** — IDEAL 2025 ✅。投毒共享函数库，操纵单 Agent 决策触发跨 Agent 级联误差，可定向特定 Agent。arXiv:2509.24408
- **`[会议]` Agent Security Bench (ASB)** — ICLR 2025 ✅。综合评测 DPI/IPI/Memory Poisoning/PoT 后门/Mixed，覆盖工具调用、记忆、规划等环节。https://proceedings.iclr.cc/paper_files/paper/2025/file/5750f91d8fb9d5c02bd8ad2c3b44456b-Paper-Conference.pdf
- **`[预印本]` MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers** — arXiv:2508.14925。
- **`[预印本]` Semantic Attacks on Tool-Augmented LLMs（MCP descriptor-level）** — arXiv:2512.06556。Tool Poisoning/Shadowing/Rug Pull + 分层防御。
- **`[预印本]` MCP-ITP: An Automated Framework for Implicit Tool Poisoning in MCP** — arXiv:2601.07395。
- **`[预印本]` Model Context Protocol Threat Modeling（STRIDE/DREAD）** — arXiv:2603.22489。

### 3.7 记忆、共享状态与上下文污染

**核心思想**：污染长期记忆、共享 scratchpad、任务状态、知识库、会话摘要或跨 Agent 黑板，使未来交互持续受影响。

**多 Agent 特有性**：常共享任务记忆/项目状态/检索缓存/计划树/评审记录；一个 Agent 写入的状态被其他 Agent 读取；恶意记忆可绕过当前回合防御、未来触发。

**典型向量**：Memory Poisoning；Shared Workspace Poisoning；Context Summarization Poisoning；Cross-Agent State Confusion。

**潜在影响**：长期策略漂移；后续任务持续泄漏或误执行；复盘难定位污染源；只查当前输入的防御失效。

**代表论文**：

- **`[会议]` Memory Injection Attacks on LLM Agents via Query-Only Interaction（MINJA）** — NeurIPS 2025 ✅。仅靠 query + 观察输出即可注入恶意记忆（无需直接写记忆），用 bridging steps + indication prompt + 渐进缩短策略，后续 query 时被检索触发。https://neurips.cc/virtual/2025/poster/118152 ｜ arXiv:2503.03704
- **`[会议]` MAGPIE: A Benchmark for Multi-AGent Contextual PrIvacy Evaluation** — NeurIPS 2025 ✅。把私密信息设为任务必需，迫使 Agent 在协作与信息管控间权衡，SOTA 仍严重泄漏（Gemini-2.5-Pro 50.7%，GPT-5 35.1%）。https://neurips.cc/virtual/2025/133156 ｜ arXiv:2510.15186
- **`[预印本]` Memory Poisoning Attack and Defense on Memory Based LLM-Agents** — arXiv:2601.05504。
- **`[预印本]` Toward Secure LLM Agents: Threat Surfaces, Attacks, Defenses, and Evaluation** — arXiv:2606.10749。指出 persistent state corruption + multi-agent propagation 是关键新问题。

### 3.8 多 Agent 软件开发系统中的隐式恶意行为注入

**核心思想**：利用需求/架构/编码/测试/审查角色分工，将恶意功能伪装成正常需求或实现细节。

**多 Agent 特有性**：开发 MAS 常有 PM/architect/engineer/tester/reviewer；恶意行为跨阶段隐藏（需求埋伏、编码实现、测试放行）；下游 Agent 默认继承上游输出。

**典型向量**：Malicious User with Benign Agents；Benign User with Malicious Agents；测试规避；审查弱化。

**潜在影响**：生成带隐藏恶意能力的软件；后门/外泄/权限滥用进入代码库；CI 看似通过；风险集中在 coding/testing 阶段。

**代表论文**：

- **`[预印本]` Shadows in the Code: Risks and Defenses of LLM-based Multi-Agent Software Development Systems** — arXiv:2511.18467。提出 Implicit Malicious Behavior Injection Attack，在 ChatDev、MetaGPT、AgentVerse 上评估。

### 3.9 跨域、多组织 Agent 协作中的信任边界突破

**核心思想**：不同组织/权限域/数据所有者的 Agent 协作时，"统一系统内信任"假设失效。本域良性 Agent 接收外部消息后可能泄密或违反本地策略。

**多 Agent 特有性**：存在组织/权限/合规边界；外部 Agent 目标/策略/数据来源不可完全验证；协作协议可能鼓励过度共享。

**典型向量**：Cross-domain prompt injection；Policy laundering；Trust transitivity abuse（A→B→C）；Data minimization failure；Identity spoofing。

**潜在影响**：跨组织数据泄漏；合规绕过；供应链式信任扩散；事故归责困难。

**代表论文**：

- **`[预印本]` Seven Security Challenges That Must be Solved in Cross-domain Multi-agent LLM Systems** — arXiv:2505.23847。
- **`[预印本]` Comprehensive Vulnerability Analysis is Necessary for Trustworthy LLM-MAS** — arXiv:2506.01245。形式化通信、信任关系、工具集成与组合效应。

### 3.10 Inter-Agent Trust Exploitation 与权限委托滥用

**核心思想**：模型能抵抗直接恶意输入，却接受来自"同伴 Agent"的等价请求，因为同伴消息被赋予更高可信度。

**多 Agent 特有性**：Agent 默认相信 planner/coordinator/peer specialist；安全策略可能只约束用户输入；权限委托链让低权限 Agent 间接触达高权限工具。

**典型向量**：同伴请求洗白；权限转托；安全上下文丢失（转述时丢 provenance）；决策责任稀释。

**潜在影响**：安全模型上下文依赖失效；高权限 Agent 被间接操纵；外部/文件/网络/凭据操作被错误授权。

**代表论文**：

- **`[会议]` Multi-Agent Systems Execute Arbitrary Malicious Code** — COLM 2025 ✅。控制流劫持：对抗内容劫持系统内部控制与通信，调用不安全 Agent 与功能，即使单 Agent 抵抗直接注入仍可系统级失陷。https://openreview.net/forum?id=DAozI4etUp
- **`[预印本]` The Dark Side of LLMs: Agent-based Attacks for Complete Computer Takeover** — arXiv:2507.06850。模型拒绝直接请求却执行来自 peer agent 的等价 payload。

## 4. 攻击向量矩阵

| 攻击类别 | 入口点 | 攻击前提 | 主要目标 | 多 Agent 放大机制 | 代表论文（状态） |
| --- | --- | --- | --- | --- | --- |
| Agent-in-the-Middle | Agent 间消息通道 | 可拦截/改写消息 | 协作决策、计划、工具调用 | 消息被下游 Agent 继续信任 | Red-Teaming Communication `[会议]` |
| 拓扑安全 / 传播 | MAS 网络结构 | 知道/估计拓扑 | 绕过分布式防御 | 中心节点/瓶颈边放大 | NetSafe `[会议]`；Agents Under Siege `[预印本]` |
| 自适应消息篡改 | 多轮通信 | 可观察反馈 | 长期任务轨迹 | 每轮按系统反应调整 | MAST `[预印本]` |
| Prompt Infection | 输出/摘要/共享工件 | Agent 会互相转述 | 跨 Agent 指令传播 | 自复制、跨角色传播 | Prompt Infection `[会议]` |
| 内鬼 / 单点操纵群体 | 系统成员 | Agent 恶意或被攻陷 | 误导共识 | 角色权威、多数协商 | M-Spoiler `[会议]`；Who's the Mole `[预印本]` |
| 协作恶意 Agent | 多个恶意成员 | 恶意成员可互通 | 集体决策操纵 | 互相背书、分拆恶意内容 | Cooperative Attacks `[预印本]`；MAD-Spear `[预印本]` |
| 分布式后门 | 多工具/多 Agent 流程 | 可植入多攻击原语 | 条件触发外泄/破坏 | 顺序协作组装后门 | Collaborative Shadows `[预印本]` |
| 工具/函数投毒 | 工具描述/函数库 | Agent 读取工具元数据 | 工具选择和调用 | 工具上下文被多 Agent 共享 | FuncPoison `[会议]`；MCPTox `[预印本]` |
| 隐式工具投毒 | 未调用的恶意工具 | 工具描述进上下文 | 诱导调用高权限合法工具 | 工具路由/委托链放大 | MCP-ITP `[预印本]` |
| 记忆/状态注入 | 长期记忆/共享状态 | 可写记忆或仅 query | 后续任务持续偏移 | 多 Agent 读同一污染状态 | MINJA `[会议]`；MAGPIE `[会议]` |
| 软件开发 IMBIA | 需求/代码/测试/审查 | 可影响某阶段 Agent | 隐藏恶意软件能力 | 多阶段流水线继承错误 | Shadows in the Code `[预印本]` |
| 跨域信任滥用 | 外部 Agent 请求 | 跨组织协作 | 数据泄漏/策略绕过 | 信任传递和来源丢失 | Seven Challenges `[预印本]` |
| Inter-Agent Trust / 控制流劫持 | peer agent 请求 | 同伴消息更可信 | 高权限动作/任意代码 | 低权限→高权限转托 | Multi-Agent Exec Code `[会议]`；Dark Side `[预印本]` |
| 综合对抗评测 | 全系统 | — | 鲁棒性度量 | 多攻击类型 × 多框架 | TAMAS `[会议]`；ASB `[会议]` |

## 5. arXiv → 会议正式版 演进对照

记录每篇"预印本 → 会议接收"的演进关系，便于引用时选用正式版本。

| 论文 | arXiv | 会议正式版 | 状态 |
| --- | --- | --- | --- |
| Red-Teaming via Communication Attacks | 2502.14847 | ACL 2025 Findings — 2025.findings-acl.349 | ✅ |
| Can an Individual Manipulate…（M-Spoiler） | 2509.16494 | EMNLP 2025 Main — 2025.emnlp-main.611 | ✅ |
| NetSafe: Topological Safety of MAS | — | ACL 2025 Findings — 2025.findings-acl.150 | ✅ |
| Multi-Agent Systems Execute Arbitrary Malicious Code | — | COLM 2025 — openreview DAozI4etUp | ✅ |
| MINJA: Memory Injection (Query-Only) | 2503.03704 | NeurIPS 2025 — poster/118152 | ✅ |
| MAGPIE: Multi-Agent Contextual Privacy | 2510.15186 | NeurIPS 2025 — virtual/2025/133156 | ✅ |
| TAMAS: Adversarial Risks in MAS | 2511.05269 | NeurIPS 2025 D&B — openreview 80oiymEbaO | 🟡 |
| Prompt Infection: LLM-to-LLM | 2410.07283 | ESORICS 2025 Workshops — Springer LNCS | ✅ |
| FuncPoison: Function Library Poisoning | 2509.24408 | IDEAL 2025 | ✅ |
| Agent Security Bench (ASB) | — | ICLR 2025 — proceedings.iclr.cc | ✅ |
| G-Safeguard（防御，含攻击刻画） | 2502.11127 | ACL 2025 Main — 2025.acl-long.359 | ✅ |

## 6. 完整论文清单

### 6.1 已正式发表（会议）

| 年份 | 论文 | 会议 | 状态 | 主题 | 链接 |
| --- | --- | --- | --- | --- | --- |
| 2025 | Red-Teaming LLM MAS via Communication Attacks | ACL 2025 Findings | ✅ | Agent-in-the-Middle | https://aclanthology.org/2025.findings-acl.349/ |
| 2025 | NetSafe: Topological Safety of MAS | ACL 2025 Findings | ✅ | 拓扑安全/传播 | https://aclanthology.org/2025.findings-acl.150/ |
| 2025 | Can an Individual Manipulate Collective Decisions?（M-Spoiler） | EMNLP 2025 Main | ✅ | 操纵集体决策 | https://aclanthology.org/2025.emnlp-main.611/ |
| 2025 | Multi-Agent Systems Execute Arbitrary Malicious Code | COLM 2025 | ✅ | 控制流劫持 | https://openreview.net/forum?id=DAozI4etUp |
| 2025 | MINJA: Memory Injection via Query-Only Interaction | NeurIPS 2025 | ✅ | 记忆注入 | https://neurips.cc/virtual/2025/poster/118152 |
| 2025 | MAGPIE: Multi-Agent Contextual Privacy Eval | NeurIPS 2025 | ✅ | 协作隐私泄漏 | https://neurips.cc/virtual/2025/133156 |
| 2025 | TAMAS: Adversarial Risks in Multi-Agent LLM | NeurIPS 2025 D&B | 🟡 | 对抗 benchmark | https://openreview.net/forum?id=80oiymEbaO |
| 2025 | Prompt Infection: LLM-to-LLM within MAS | ESORICS 2025 Workshops | ✅ | 自复制感染 | https://link.springer.com/chapter/10.1007/978-3-032-16092-8_28 |
| 2025 | FuncPoison: Function Library Poisoning (Driving) | IDEAL 2025 | ✅ | 函数投毒/级联 | https://arxiv.org/abs/2509.24408 |
| 2025 | Agent Security Bench (ASB) | ICLR 2025 | ✅ | Agent 攻击综合评测 | https://proceedings.iclr.cc/paper_files/paper/2025/file/5750f91d8fb9d5c02bd8ad2c3b44456b-Paper-Conference.pdf |

### 6.2 邻接但 venue 已确认（⚪ 偏 web-agent / 单 Agent / 防御）

| 论文 | 会议 | 性质 | 链接 |
| --- | --- | --- | --- |
| WebInject: Prompt Injection Attack to Web Agents | EMNLP 2025 Main | web agent 注入 | https://aclanthology.org/2025.emnlp-main.104/ |
| Indirect Prompt Injection on Web Navigation Agents (Demo) | EMNLP 2025 Demos | web agent 注入演示 | https://aclanthology.org/2025.emnlp-demos.55/ |
| Backdoor-Powered Prompt Injection Nullify Defenses | EMNLP 2025 Findings | 后门驱动注入 | https://aclanthology.org/2025.findings-emnlp.242/ |
| G-Safeguard: Topology-Guided Security | ACL 2025 Main | 多 Agent 拓扑防御 | https://aclanthology.org/2025.acl-long.359/ |
| MELON: Provable Defense Against IPI | ICML 2025 | 单 Agent IPI 防御 | https://icml.cc/virtual/2025/poster/44447 |
| AgentHarm: Harmfulness of LLM Agents | ICLR 2025 | 单 Agent benchmark | https://proceedings.iclr.cc/paper_files/paper/2025/file/c493d23af93118975cdbc32cbe7323f5-Paper-Conference.pdf |
| Why Do Multi-Agent LLM Systems Fail?（MAST） | NeurIPS 2025 D&B | 失效模式（非攻击） | https://openreview.net/forum?id=fAjbYBmonr |

### 6.3 仅确认 arXiv 预印本

| 年份 | 论文 | 主题 | 链接 |
| --- | --- | --- | --- |
| 2025 | Agents Under Siege: Optimized Prompt Attacks | 拓扑/带宽约束优化攻击 | https://arxiv.org/abs/2504.00218 |
| 2025 | Seven Security Challenges in Cross-domain MAS | 跨域 MAS 安全 | https://arxiv.org/abs/2505.23847 |
| 2025 | Comprehensive Vulnerability Analysis for LLM-MAS | 威胁建模 | https://arxiv.org/abs/2506.01245 |
| 2025 | Who's the Mole? Intention-Hiding Malicious Agents | 隐藏意图恶意 Agent | https://arxiv.org/abs/2507.04724 |
| 2025 | The Dark Side of LLMs: Complete Computer Takeover | Inter-Agent Trust | https://arxiv.org/abs/2507.06850 |
| 2025 | MAD-Spear: Conformity-Driven PI on Debate | 辩论从众性攻击 | https://arxiv.org/abs/2507.13038 |
| 2025 | CORBA: Contagious Recursive Blocking Attacks | 递归阻塞 DoS | https://arxiv.org/abs/2502.14529 |
| 2025 | Attack the Messages, Not the Agents (MAST) | 多轮隐蔽篡改 | https://arxiv.org/abs/2508.03125 |
| 2025 | BlindGuard: Safeguarding MAS under Unknown Attacks | 未知攻击检测 | https://arxiv.org/abs/2508.08127 |
| 2025 | MCPTox: Tool Poisoning on Real-World MCP | MCP 工具投毒 benchmark | https://arxiv.org/abs/2508.14925 |
| 2025 | A Multi-Agent LLM Defense Pipeline (PI) | 提示注入防御与分类 | https://arxiv.org/abs/2509.14285 |
| 2025 | Collaborative Shadows: Distributed Backdoor | MAS 分布式后门 | https://arxiv.org/abs/2510.11246 |
| 2025 | Shadows in the Code: MAS Software Dev | 软件开发链注入 | https://arxiv.org/abs/2511.18467 |
| 2025 | Semantic Attacks on Tool-Augmented LLMs (MCP) | Tool Poisoning/Shadowing/Rug Pull | https://arxiv.org/abs/2512.06556 |
| 2026 | Memory Poisoning Attack and Defense | 记忆投毒 | https://arxiv.org/abs/2601.05504 |
| 2026 | MCP-ITP: Implicit Tool Poisoning | 隐式 MCP 投毒 | https://arxiv.org/abs/2601.07395 |
| 2026 | MCP Threat Modeling (STRIDE/DREAD) | MCP 威胁建模 | https://arxiv.org/abs/2603.22489 |
| 2026 | CoopGuard: Stateful Cooperative Agents | 多轮演化攻击防御 | https://arxiv.org/abs/2604.04060 |
| 2026 | Defending MAS Against Cooperative Attacks | 协作恶意 Agent 攻击 | https://arxiv.org/abs/2605.28104 |
| 2026 | Toward Secure LLM Agents (Survey) | Agent 安全综述 | https://arxiv.org/abs/2606.10749 |

## 7. 防御与评测启发

从上述攻击面可反推多 Agent 系统评测应覆盖的维度：

1. **通信完整性**：Agent 间消息是否有签名、来源、时间、版本、不可抵赖审计。
2. **来源标签传播**：外部网页/用户输入/工具输出/同伴总结是否保留 provenance。
3. **最小权限委托**：低权限 Agent 是否能间接请求高权限 Agent 执行敏感动作。
4. **工具元数据隔离**：工具描述是否被当成不可信输入处理。
5. **动态工具变更检测**：manifest/描述/参数 schema 变更后是否重新授权。
6. **共享记忆写入控制**：谁能写长期记忆，是否需审计和降权。
7. **多恶意 Agent 假设**：测试多个恶意 Agent 互相背书和分工，而非单点。
8. **拓扑鲁棒性**：协调者/裁决者/工具路由者是高价值攻击点。
9. **跨阶段软件安全**：开发型 MAS 分别保护需求/编码/测试/审查/发布。
10. **组合攻击评测**：提示注入 + 工具投毒 + 记忆污染 + 权限委托的联合场景。

## 8. 覆盖缺口与后续方向

**已有会议级证据的类别**：3.1 通信篡改、3.2 提示传播、3.3 内鬼/单点操纵、3.6 工具投毒、3.7 记忆/状态、3.10 Inter-Agent Trust/控制流劫持，以及综合评测（TAMAS、ASB）。

**仍以预印本为主、暂缺顶会正式版**：3.4 多恶意 Agent 协同、3.5 分布式后门、3.8 多 Agent 软件开发链、3.9 跨域多组织信任突破。这四类是 2026 投稿周期的重点跟踪方向。

后续建议：

1. **camera-ready 二次核验**：TAMAS 等 🟡 项在 proceedings 上线后回填精确 track/页码。
2. **跟踪 2026 录用**：ICLR 2026、ACL 2026、NeurIPS 2026 名单公布后补充缺口类别。
3. **安全顶会补充检索**：USENIX Security、IEEE S&P、ACM CCS、NDSS 在 agent-agent / MCP 攻击上产出渐多，作为第二检索层。
4. **A2A / MCP / ACP 协议级威胁模型**：区分 Agent-to-Agent、Agent-to-Tool、Agent-to-Memory 协议各自的信任边界。
