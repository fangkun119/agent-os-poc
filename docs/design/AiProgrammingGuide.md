# AgentOS AI 编程指南

> 本文档定义 AgentOS 的 AI 编程实施思路。主体思路是用 **Spec-Kit** 完成主体开发，把已有的需求文档和技术方案喂给 Spec-Kit，按五大核心能力拆成 5 个 user story 逐步实施；后续增量阶段切换到手动提示词配合 Claude Code。前置阅读《项目篇 AgentOS 业界调研》《AgentOS 需求文档》《AgentOS 技术方案》。本文档讲思路和拆解方法，不绑定具体时间安排，也不展开提示词细节。

> 本文档以最新技术方案为准：核心阶段交付的是 AgentOS 的运行时内核，Maven 模块为 9 个（TechnicalSolution.md - `10. 项目工程结构`），五大核心能力（对接 LLM、ReAct、Memory、Tool、Web Service）作为 5 个 user story 的骨架。

---

## 1. 实施总览

### 1.1 主体思路：Spec-Kit + 手动提示词的混合模式

AgentOS 的 AI 编程实施分两个阶段，两个阶段用不同的协作工具：

| 阶段 | 工具 | 适用场景 |
|------|------|---------|
| **主体开发阶段** | Spec-Kit | 从零开发 AgentOS 1.0 的五大核心能力，9 个 Maven 模块 |
| **增量开发阶段** | 手动提示词 + Claude Code | 扩展功能、修 bug、加 Plugin Tool 等小颗粒度增量 |

这两个阶段的边界很清晰：**Spec-Kit 适合大颗粒度 greenfield，手动提示词适合小颗粒度增量**。AgentOS 主体开发是前者，社区接力是后者，工具选择跟工作性质匹配。

---

### 1.2 跟需求文档 + 技术方案的关系

实施指引不重写需求和技术方案，而是把已有文档喂给 Spec-Kit。具体对应关系：

| Spec-Kit 输入 | 来源文档 | 作用 |
|--------------|---------|------|
| `/speckit.specify` 输入 | 需求文档 | Spec-Kit 把需求文档转成 5 个 user story 的 spec |
| `/speckit.plan` 输入 | 技术方案 | Spec-Kit 把技术方案转成模块化的实施 plan |
| `constitution.md` | DemandAnalysis.md - `3. 设计目标` + TechnicalSolution.md - `1.1 关键技术决策` | 非协商原则 |
| acceptance criteria | DemandAnalysis.md - `13. 验收标准` 2 个验收 Demo | 直接复用 |

已有文档的投入不浪费，Spec-Kit 只是把它们转换成 AI agent 能直接消费的格式。

> **关键注意**：技术方案是 `/speckit.plan` 的输入，所以 plan 里的模块结构必须跟 TechnicalSolution.md - `10. 项目工程结构`的 9 个模块一致，喂文档时确保用的是最新版技术方案，否则生成的 plan 会按错误的模块数拆分。

---

### 1.3 拆解策略：按 user story 拆，不按时间拆

整个 AgentOS 主体开发按 **5 个 user story** 组织，每个对应一个核心能力。

5 个 user story 不是平行的，它们之间有明确的依赖关系，依赖关系决定推进顺序：

| User Story | 核心能力 | 依赖 | 可并行 |
|-----------|---------|------|--------|
| **US-1** | 对接 LLM（Provider 抽象） | 无 | — |
| **US-2** | ReAct 循环（Agent 大脑） | US-1 | — |
| **US-3** | Memory 三层记忆 | US-2 | 与 US-4 并行 |
| **US-4** | Plugin Tool 体系 | US-2 | 与 US-3 并行 |
| **US-5** | Web Service | US-1 ~ US-4 全部 | — |

**推进顺序**：US-1 → US-2 → （US-3 ∥ US-4）→ US-5

- US-1 是基础，没有 LLM 调用所有 Agent 能力都跑不起来
- US-2 依赖 US-1，ReAct 循环每迭代都要调 LLM
- US-3 + US-4 并行依赖 US-2（Memory 注入 ReAct 的 prompt，Tool 被 ReAct 调用）
- US-5 依赖前 4 个，对外暴露所有能力

> 具体推进的时间投入由项目方根据团队情况决定。本文档按依赖顺序拆，不规定时长。需求文档和技术方案定的核心阶段节奏是 4 周每周 3 小时，5 个 user story 跟这个节奏的对应关系见 TechnicalSolution.md - `13. 实施节奏（4 周）`，本文档不重复。

这套 user story 拆法跟 Spec-Kit 的机制天然契合。Spec-Kit 的 `/speckit.tasks` 命令本身就是按 user story 组织任务的，每个 user story 成为一个独立的实施 phase，任务之间按依赖排序、可并行的标记出来。

---

## 2. Spec-Kit 跟 AgentOS 的匹配度评估

写实施计划之前先回答一个根本问题：Spec-Kit 真的适合 AgentOS 项目吗？

### 2.1 Spec-Kit 适合什么场景

Spec-Kit 是 GitHub 开源的 spec-driven development 工具链，是 2026 年增长最快的开发者工具之一，社区采用度很高，支持二十多种 AI coding agent。它把 AI 辅助编码结构化成可重复的 specify → plan → tasks → implement 流程，核心理念是让 spec 成为代码行为的契约和单一事实来源，把 AI agent 从"代码生成器"变成"按规格干活的协作者"，对治 vibe coding。

**社区共识适合的场景：**
- medium 到 large greenfield 项目（从零开发，工程量中到大，模块跨多个文件夹）
- 需求清晰（上游有明确的需求文档或产品决策）
- AI agent 协作（用 Claude Code、Copilot、Cursor 等做主体开发）
- 方法论场景（强制 spec-driven 流程，团队能学到工程方法论）

**不适合的场景：**
- 小 feature、快速原型、单文件改动（流程开销大于收益）
- 大型 brownfield 项目改造（legacy 代码上下文太复杂，超出 LLM context limit）
- 探索性研究项目（需求未定就跑 spec 会反复返工）

### 2.2 AgentOS 的匹配度判断

对照 Spec-Kit 适合的场景逐条评估 AgentOS：

| 评估维度 | AgentOS 情况 | 匹配度 |
|---------|------------|--------|
| greenfield | 从零开发的全新项目，不是改造现有代码 | ✅ 完全匹配 |
| 规模 | 9 个 Maven 模块、五大核心能力清晰，典型 medium 规模 | ✅ 完全匹配 |
| 需求清晰 | 已有完整的需求文档 + 技术方案，五大核心能力都有 user story 级别描述 | ✅ 完全匹配 |
| AI agent 协作 | AgentOS 本来就是用 Claude Code 做主体开发 | ✅ 完全匹配 |
| 方法论场景 | Spec-Kit 的强制流程让产出对齐需求，对开发者掌握工程方法论很有价值 | ✅ 匹配 |

**结论**：Spec-Kit 是 AgentOS 主体开发的最佳工具选择。社区在 brownfield 项目上对 Spec-Kit 有争议，但 AgentOS 是纯 greenfield，这些争议不适用。

### 2.3 Spec-Kit 的局限和应对

| 局限 | 描述 | AgentOS 的应对 |
|------|------|-------------|
| 流程对小增量过重 | Spec-Kit 完整流程对小改动开销过大 | AgentOS 主体开发是大颗粒度，增量阶段切换到手动提示词 |
| spec 不会自动跟实现同步 | AI agent 在 implement 阶段可能偏离 spec | 每 feature 的 tasks 生成后跑 `/speckit.analyze` 做 spec/plan/tasks 间一致性检查；spec 与代码的漂移靠 constitution 人工检查 + 测试兜底 |
| context limit 在大型 brownfield 上失效 | 十万级文件的 legacy 项目 LLM 看不全 | AgentOS 是纯 greenfield，整个项目在 LLM context window 内，不适用 |
| Spec-Kit 本身在快速迭代 | 命令名、artifacts 格式、集成方式都还在变 | 本文档不锁定具体版本细节，具体命令以实施时官方文档为准 |

---

## 3. 准备阶段

准备阶段是正式实施前的脚手架工作，由项目方完成，产出 constitution 与首个 feature 的 spec/plan，让后续每个 user story 的实施都有清晰的依据。

### 3.1 Spec-Kit 安装 + Claude Code 配置

Specify CLI 是 Spec-Kit 的入口工具（Python 实现，需要 Python 3.11+，推荐用 `uv` 安装）。安装后通过 `specify init` 初始化 AgentOS 项目的 Spec-Kit 工作区，工作区里有 `.specify/memory/constitution.md` 以及 spec、plan、tasks 等 artifacts 的目录结构，spec/plan/tasks 按 feature 组织在 `specs/<0001-feature>/…` 目录下。

Claude Code 是主推的 AI agent，Spec-Kit 官方支持 Claude Code。具体集成方式（早期是 slash 命令，现在 Claude Code 走 skills 模式，初始化时通过参数指定）以官方文档为准。

---

### 3.2 `/speckit.constitution`：写 AgentOS 项目宪章

`constitution.md` 是项目的 **non-negotiable principles**，所有后续 spec、plan、tasks、implement 都要遵守。AgentOS 的 constitution 从 DemandAnalysis.md - `3. 设计目标` + TechnicalSolution.md - `1.1 关键技术决策`提炼：

| # | 原则 | 说明 |
|---|------|------|
| 1 | JDK 21 + Spring Boot 3.x 单体应用 | Maven 多模块单体，单二进制部署（模块数由 plan.md 对照 TechnicalSolution.md - `10. 项目工程结构`维护） |
| 2 | 五大核心能力优先 | 核心阶段交付运行时内核，企业级治理层放扩展阶段 |
| 3 | 自实现 ReAct 循环 | 不直接用 Spring AI 的 Agent 抽象 |
| 4 | **Spring AI 只用一半** | 只用 Provider 抽象、协议转换、@Tool schema 生成；**禁用自动 tool 执行**；tool 调度完全由 `ReActLoop` + `ToolExecutor` 控制。**最容易被写错的一条** |
| 5 | Plugin Tool 三档接入 | 主推 `AGENT.md` 目录 + MCP 零代码方式 |
| 6 | SQLite 关系持久化 + LongTermMemoryStore 接口 + Markdown 默认档（接口预留 `memory.backend` 切换，SQLite/Mem0 档随后补齐） | 进程内不自建向量层，语义检索经 Mem0 档外部集成；`tool_invocations` 和 `llm_calls` **核心阶段就写入落库** |
| 7 | 每个 user story 完成后有可验证成果（相邻 user story 可合并演示，如 US-1+US-2 合跑 Demo 一） | 优先级是跑通而非完美 |

> `constitution.md` 写一次定下来，整个主体开发期间不改。如果中途发现某条原则不对，停下来重新讨论，**不允许 AI agent 自己修改 constitution**。

---

### 3.3 `/speckit.specify`：把需求文档转成 5 个 user story

`/speckit.specify` 命令的输入是需求文档，输出是 5 个 user story 的 spec，每个 user story 对应一个核心能力。

5 个 user story 按依赖关系排推进顺序，而不是按重要性。这里要特别说明：US-5 Web Service 排在最后实施，是因为它依赖前四个能力都就绪，**不是因为它不重要**。恰恰相反，Web Service 是 AgentOS 区别于个人助手项目的关键能力，重要性很高。本文档不用 P1/P2/P3 这种优先级标记，避免被误读成"靠后的可以不做"，只讲依赖顺序。

每个 user story 的 acceptance criteria 直接复用 DemandAnalysis.md - `13. 验收标准`的 2 个验收 Demo（每日天气、每日科技日报），各 user story 分别覆盖 Demo 的不同能力面：

| User Story | 对应 Demo | 覆盖的能力面 |
|-----------|---------|------|
| US-1 + US-2 | Demo 一（每日天气） | LLM + ReAct 循环、内置 HTTP Tool |
| US-3 | Demo 二（每日科技日报） | Memory 长期记忆（日报体现用户偏好） |
| US-4 | Demo 二（每日科技日报） | 零代码 Agent 目录 + MCP、Skill 渐进式披露 |
| US-5 | Demo 一 + Demo 二 | Web Service 端点验证（`GET /api/v1/sessions/{id}` 查到自动触发的最近对话记录等）；US-5 的定时任务与通知类 task 完成后，两个 Demo 以"钟推"完整跑通，并加 NotifyTools 推送（Demo 一的 notify 能力面） |

每个 user story 一个 feature，各跑一轮 specify→plan→tasks：`/speckit.specify` 针对单个 feature 生成 `specs/<feature>/spec.md`，AI agent 据此理解该 feature 要做什么。跑完后建议跑一次 `/speckit.clarify`，AI agent 会问几个澄清问题（比如 max iterations 默认值、对话历史截断策略等），这一步可选但推荐。

---

### 3.4 `/speckit.plan`：把技术方案转成实施 plan

`/speckit.plan` 命令的输入是技术方案 + 该 feature 上一步生成的 `specs/<feature>/spec.md` + `constitution.md`，输出是该 feature 的实施 plan。Plan 包含：

- 技术栈选型（JDK 21 + Spring Boot 3.x + Spring AI 官方 starter + SQLite + Picocli）
- 9 个 Maven 模块的职责（对照 TechnicalSolution.md - `10. 项目工程结构`）
- 关键技术决策的展开（自实现 ReAct、Spring AI 只用一半的边界、Plugin Tool 三档、SQLite + MEMORY.md、审计 day one 落库）
- 数据流和模块间协作（`PromptBuilder` + `ProviderService` + `ToolExecutor` + `MemoryService` 三层门面）

**Plan 生成后人工 review 是必要环节**。AI agent 可能根据自己对技术方案的理解做了不该做的取舍，重点检查：

- [ ] 有没有把 Memory 简化成跟 Session 合并（应该是 `MemoryService` 三层统一门面）
- [ ] 有没有把 Tool 又拆成多个模块（应该是合并的 `agentos-tool` 一个模块）
- [ ] 有没有把 `AgentLoader`/`AGENT.md` 当成 Tool（Agent 目录应该归 core 的 `ContextLoader`，正文注入 prompt）
- [ ] 有没有启用 Spring AI 的自动 tool 执行（必须禁用）
- [ ] 超时是否被硬编码在代码里（应为分步预算 + 配置覆盖；并检查是否实现了"按 Agent 覆盖 LLM 单次调用超时或 MCP 超时"——两项都不存在，LLM 档与 MCP 两档超时仅全局，裁决见 TechnicalSolution.md - `7.4 关键设计点`）
- [ ] 有没有把长期记忆简化成无接口的单档（应为 LongTermMemoryStore 接口 + 默认 Markdown 档，预留 `memory.backend` 切换）

Review 通过后 `plan.md` 锁定。

---

### 3.5 准备阶段交付物清单

准备阶段结束时，AgentOS 项目仓库里应该有：

```text
.specify/
└── memory/
    └── constitution.md       # 非协商原则集
specs/
├── 0001-llm-provider/        # US-1
│   ├── spec.md
│   ├── plan.md
│   └── tasks.md
├── …
└── 0005-web-service/         # US-5
    ├── spec.md
    ├── plan.md
    └── tasks.md
docs/
├── DemandAnalysis.md         # 需求文档（来源参考）
├── TechnicalSolution.md      # 技术方案（来源参考）
├── IndustryResearch.md       # 业界调研（来源参考）
└── AiProgrammingGuide.md     # 本文档
```

目录结构以 `specify init` 后实际生成为准。

准备阶段完成后，constitution 与首个 feature 的实施依据就绪，其余 feature 随实施逐个补齐，可以按依赖关系顺序推进（5 个 feature 的 artifacts 随实施逐个补齐，图示为最终形态）。

---

## 4. 基于 Spec-Kit 的实施拆解

准备阶段产出 constitution 与首个 feature 的 spec/plan，其余 feature 轮到时各跑一轮 specify→plan→tasks；下面按 5 个 user story 拆解具体实施。每个 user story 的拆解结构一致：核心目标、涉及的 Maven 模块、Spec-Kit 任务拆分思路、关键 task 颗粒度、验收 Demo。模块名以 TechnicalSolution.md - `10. 项目工程结构`的 9 模块为准。

---

### 4.1 US-1：对接 LLM（核心能力一）

**核心目标**：让 AgentOS 能调任意主流 LLM，Agent 不感知具体调的是哪家。LLM 调用的复杂度都被 Spring AI 官方 starter 吸收（MiniMax 走原生 starter，spike/007-react-loop/README.md 第二组 D5），AgentOS 只在它之上做一层薄包装。

**涉及的 Maven 模块**：
- `agentos-core`（`AgentOSTool` 接口、`Session`、`Profile`、`ContextLoader` 等核心抽象）
- `agentos-provider`（核心能力一）
- `agentos-boot`（Spring Boot 启动模块）

**Spec-Kit 任务拆分思路**：`/speckit.tasks` 针对 US-1 拆任务，按依赖关系排序，标记可并行任务。预期产出的 task 大类：

| Task 类别 | 主要内容 |
|----------|---------|
| 环境搭建类 | Maven 多模块骨架 9 个模块、Spring Boot 启动配置、Spring AI 官方 starter 依赖（含 MiniMax 原生 starter） |
| 核心抽象类 | `AgentOSTool` 接口、`Profile` 数据结构、`Message` 数据结构 |
| Provider 实现类 | `ProviderService` 实现、provider name 到 `ChatModel` 的显式映射、Function Calling 适配（把 AgentOSTool 抽象转成 Spring AI 工具调用格式，不做自动执行；ToolCallback 自适配归 agentos-tool，2026-10-15 E4 裁决，见 TechnicalSolution.md - `6.4 Plugin Tool 方式二：自己写 MCP server`） |
| 配置类 | `application.yaml` 配置四条腿全部跑通（四个 Provider 均已有密钥）：`minimax` 原生腿主用——`spring.ai.minimax.*`、缺省 MiniMax-M2.7、base-url 写纯主机（spike/007 第二组 D5）；`openai` 官方 starter 接 MiniMax OpenAI 兼容端点（缺省 MiniMax-M2.7）、`anthropic` 官方 starter 接 MiniMax Anthropic 兼容端点（缺省 MiniMax-M3）；`zhipu` 官方 starter `spring-ai-starter-model-zhipuai`（属性族与 base-url 可配性 W1 核验），不通时回退 OpenAI 兼容显式构造（spike/007 第二组 V9/D8），四条腿以可调用为准；DeepSeek / Kimi 待账号到位后按新增 Provider 流程扩展），API key 经 `${环境变量名}` 占位注入（`spring.ai.*` 密钥与连接始终沿用 `Spring` / `Spring AI` 环境变量占位绑定，AgentOS 自有配置由 `agentos-core` 不可变配置对象经 `agentos-boot` 绑定，`agentos-cli` 的 `ConfigLoader` 在 US-5 交付 CLI 前置校验与脱敏诊断，见 TechnicalSolution.md - `8.8 配置与密钥加载`；变量经 `source ~/.agent-os-poc/script/agent-os-env.sh` 加载，Provider 命名与密钥红线详见 docs/design/detail/model-config.md；依赖坐标与接线已实测，结论（D2/D4/D5）见 spike/007-react-loop/README.md） |
| 测试类 | 该能力面的单元测试 + 端到端 Demo 用例（每个 task 的完成标准含测试通过） |

> **关键注意**：`ProviderService` 不能靠"扫描容器里所有 `ChatModel`"来区分 Provider，多 Provider 并存时 Bean 类型相同会有歧义，必须维护 provider name 到 `ChatModel` 的显式映射（TechnicalSolution.md - `3.2 Provider 名到 ChatModel 的显式映射`）。AI agent 很容易写成类型扫描，要在 task 里点明。装配写法已由 `spike/007-react-loop` 两组实测定案（Bean 名确认、按 name 取用写法、依赖坐标），结论与样例代码见 TechnicalSolution.md - `3.2 Provider 名到 ChatModel 的显式映射` 与该 spike README，无需另设 spike。

US-1 实施完成后不立刻有 demo，因为它没有用户可见的入口，下一步 US-2 完成后跟 US-1 一起跑 Demo 一。

---

### 4.2 US-2：ReAct 循环（核心能力二）

**核心目标**：实现 Agent 的核心工作机制。即：LLM 思考是否调用工具，调用之后看结果，再决定下一步，直到给出最终响应。ReAct 循环是 AgentOS 最关键的一段代码。

**涉及的 Maven 模块**：
- `agentos-core`（`ReActLoop`、`PromptBuilder`、`ToolExecutor`、`ContextLoader`）
- `agentos-tool`（一个 HTTP Tool + `SandboxChecker` 简化版，Demo 一需要）
- `agentos-channel-cli`（`CliChannel` 与 `agentos chat` 命令实现，Demo 一需要）
- `agentos-cli`（`agentos init` 等入口）

> 注意这里 Tool 相关只有一个 `agentos-tool` 模块（技术方案已把 builtin/skill/mcp 合并），不再是旧版的多个 tool 模块。

**Spec-Kit 任务拆分思路**：预期产出的 task 大类：

| Task 类别 | 主要内容 |
|----------|---------|
| ReAct 循环类 | `ReActLoop` 主循环、`PromptBuilder`、`ToolExecutor`（含执行入口第一道入参 schema 校验，三路全覆盖，见 TechnicalSolution.md - `4.2 模块组成` / `6.7 Sandbox 检查`）、`MAX_ITERATIONS` 控制、分步超时预算（llm/tool/total 三档默认值在 application.yaml；Profile settings.timeout 仅 tool/total 两档按 Agent 覆盖、LLM 档与 MCP 两档超时仅全局，裁决见 TechnicalSolution.md - `7.4 关键设计点`，不硬编码） |
| CLI Channel 类 | `CliChannel`、`agentos chat` 命令（启动即创建 Session，session_id 保存在 CLI 进程内，进程退出即失联、下次启动是新会话）、`agentos init` 工作区初始化 |
| 基础 Tool 类 | HTTP Tool、`SandboxChecker` 简化版（GET 豁免 + 域名白名单与通配符匹配（第二周补齐）+ `TargetParser` 解析与分类 + 执行层重定向循环（上限配置键 `agentos.sandbox.http.max-redirect`，缺省 5）；设计评审 P21 决议 2026-11-02：核心阶段 HTTP 校验只保留动作形状与域名白名单，见 TechnicalSolution.md - `6.7 Sandbox 检查`） |
| AGENT.md frontmatter 解析类 | SnakeYAML、Profile 校验 |
| Session 类 | `Session` 数据结构、`SessionManager` 门面（归 `agentos-core`，内存版；职责口径：按 session_id 读取 Session、创建 Session、追加消息、按 `max-history-turns` 轮边界截取读取、会话列表（按 `last_active_at` 倒序取前 N）与 messages 首条预览读取、消息按轮原子提交入库、循环终止时写终止标记与最后活跃时间（由 `AgentService` 在 finally 调用），与 TechnicalSolution.md - `5.1 模块组成` 的 (6) 会话记忆 同口径；SQLite 存取经 core 的 `SessionStore` 接口、`SessionStore` 只由本门面使用；session_id 四元组 `<channel>-<user>-<profile>-<uuid>` 由本门面生成（uuid v4）、对调用方为不透明串；持久化放 US-5） |
| 测试类 | 该能力面的单元测试 + 端到端 Demo 用例（每个 task 的完成标准含测试通过） |

**关键 task 颗粒度**：US-2 是 Spec-Kit 拆分的重点。几个需要拆细的复杂 task：
- `ReActLoop` 主循环（核心循环逻辑精简约数十行 Java，但工程化部分如错误处理、日志、消息累积、迭代次数控制建议拆 2~3 个子 task）
- `PromptBuilder` 组装（五部分内容即 system prompt + Bootstrap + Memory + 对话历史 + Tool 列表（system prompt 含已绑定 Skill 元数据，见 TechnicalSolution.md - `4.2 模块组成`；Skill 绑定本身在 US-4 落地），建议拆成几个子 task 逐步加入）

> **再次强调 constitution 原则四**：调用 Spring AI 时只用它的协议转换和 schema 生成，**禁用它的自动 tool 执行**，tool 的实际调度由 `ToolExecutor` 控制。AI agent 实现 `ReActLoop` 时很容易顺手启用 Spring AI 的自动执行，导致 tool 被调两次，task 里要明确禁用。

US-1 + US-2 的 tasks 生成后跑 `/speckit.analyze` 检查 spec/plan/tasks 跨文档一致性。

**验收 Demo 一**：每日天气（US-1 + US-2 阶段先以"人推"验证同一链路）

对应需求文档 Demo 一。US-2 完成时通过 `agentos chat` 输入"查一下北京天气并告诉我穿什么"，Agent 通过 ReAct 循环调用 HTTP Tool 拉天气 JSON，根据数据回复穿搭建议，完整对话日志正确累积到 Session，四条腿各调通一次（`minimax` / `openai` / `anthropic` / `zhipu`）；四个 Provider 均已有密钥，以可调用为准，接线与回退口径见 TechnicalSolution.md - `13.1 第一周（3 小时）：核心能力一 + 能力二（对接 LLM + ReAct 循环）`，DeepSeek / Kimi 待账号到位后按新增 Provider 流程扩展，详见 docs/design/detail/model-config.md。定时触发（`AgentScheduler`）和 `notify` 推送在 US-5（第四周）收尾补齐后，以"钟推"完整跑通需求文档 Demo 一的验收标准（到点自动跑完整 ReAct 循环、推送、Session 可查）。

---

### 4.3 US-3：Memory 三层记忆（核心能力三）

**核心目标**：让 Agent 跨对话保留状态。核心阶段做会话 + 长期两层记忆，长期记忆经 `LongTermMemoryStore` 接口交付 Markdown 默认档（接口预留三档切换，SQLite/Mem0 档随后补齐），`MEMORY.md` 为默认档（按 `<agent>/<user>/` 分档），配两个内置 Tool 让 Agent 主动写入和读取。

**涉及的 Maven 模块**：
- `agentos-memory`（核心能力三，含 `MemoryService` 三层门面——实现 core 的 `LongTermMemoryView` 接口——与 `MarkdownMemoryStore` 默认后端、`MemoryTools`；`LongTermMemoryStore` 接口归 `agentos-core`，`SqliteMemoryStore` 档实现归 `agentos-storage`）
- `agentos-core`（`LongTermMemoryStore` 后端接口、`PromptBuilder` 集成点）

**Spec-Kit 任务拆分思路**：US-3 相对独立，依赖 US-2 但不影响 US-4。预期产出的 task 大类：

| Task 类别 | 主要内容 |
|----------|---------|
| `MemoryService` 门面类 | 三层统一门面，内部把会话记忆委托给 `SessionManager`、长期记忆委托给 `LongTermMemoryStore` 后端 |
| `LongTermMemoryStore` 接口类（归 `agentos-core`） | `append(agent, user, content, scope)`、`load(agent, user)`、`recallByKeyword(agent, user, query)`、`truncateIfNeeded(agent, user)` 四个方法，身份参数 `(agent, user)` 由 `MemoryService` 门面内部从 `ProfileContext` 取得后代入；本接口四方法的唯一消费方是 `MemoryService` 门面（`PromptBuilder` 的读路径经 core 的 `LongTermMemoryView` 接口、不直连本接口）；接口预留 `recall(mode)` 向量检索升级空间；核心阶段交付接口 + Markdown 默认档（接口预留 `memory.backend` 切换，SQLite/Mem0 档随后补齐；接口归 core，后端实现分归 memory 与 storage 两模块） |
| `MemoryTools` 类 | `save_memory` + `recall_memory` 两个内置 Tool，走 `AgentOSTool` 五方法接口（schema 手写，同其他内置 Tool，见 TechnicalSolution.md - `6.1 AgentOSTool 抽象`）；sandboxActions 申报空清单（见 TechnicalSolution.md - `6.7 Sandbox 检查`） |
| `PromptBuilder` 集成类 | 在 `PromptBuilder` 里经 core 的 `LongTermMemoryView` 接口取得长期记忆（显式传入从 `ProfileContext` 读出的当前 `<Agent, User>`；该接口由 memory 模块的 `MemoryService` 实现，其内部经 `LongTermMemoryStore.load()` 取数），不直连 memory 模块的具体类；会话历史由对话历史段独立注入、轮边界截取由会话侧 `SessionManager` 完成（内部调 `SessionStore.loadRecentRounds`），见 TechnicalSolution.md - `5.3 Memory 注入到 system prompt`；确保不破坏 US-2 跑通的 ReAct 循环 |
| `MEMORY.md` 文件管理类 | 分档路径布局（`<agent>/<user>/`）、格式约定、超长截断策略（**视图级**：只裁当次注入 prompt 的归档段视图、文件本体不回写，被裁条目仍可经 `recall_memory` 检索，见 TechnicalSolution.md - `5.1 模块组成` 的 (2) `LongTermMemoryStore` 后端接口（可插拔）） |
| 测试类 | 该能力面的单元测试 + 端到端 Demo 用例（每个 task 的完成标准含测试通过） |

US-3 的 tasks 生成后跑 `/speckit.analyze`。

**验收 Demo 二**：每日科技日报——Memory 部分（US-3 验收）

对应需求文档 Demo 二的记忆能力面。第一次对话告诉 Agent"更关注 AI 和芯片方向"，Agent 主动调 `save_memory` 写入当前 `<agent, user>` 档；重启 AgentOS 或新开会话；后续对话中 Agent 在响应里引用之前记的偏好给出建议。US-4 完成后该偏好会在日报组稿中体现，凑齐 Demo 二的记忆与零代码+MCP 能力面（定时触发与 notify 推送在 US-5（第四周）收尾补齐后，以钟推完整跑通 DemandAnalysis.md - `13. 验收标准`）。

---

### 4.4 US-4：Plugin Tool 体系（核心能力四）

**核心目标**：让业务方扩展 AgentOS 的能力。Plugin Tool 三档接入：
1. 零代码 `AGENT.md` 目录 + 复用 MCP（主推）
2. 轻代码自写 MCP server
3. 重代码 Java `@Tool` 注解

核心阶段做完三档基础设施 + 内置 Tool 补齐。验收对应需求文档 Demo 二（每日科技日报）的零代码 + MCP 能力面。

**涉及的 Maven 模块**：
- `agentos-tool`（补齐文件 Tool + Shell Tool、MCP Client、`SandboxChecker` 完整版、`ToolRegistry`，三合一模块）
- `agentos-core`（`AGENT.md` 的加载归 `ContextLoader`，不在 tool 模块；Agent 目录 `skills/` 软连接的 Skill 元数据注入同属 `ContextLoader`）

**Spec-Kit 任务拆分思路**：US-4 跟 US-3 可以并行（都依赖 US-2 但互不依赖）。预期产出的 task 大类：

| Task 类别 | 主要内容 |
|----------|---------|
| 内置 Tool 补齐类 | `read_file`、`write_file`、`list_dir`，Shell Tool 带白名单，`SandboxChecker` 完整实现（不做 IP 闸与请求头检查——设计评审 P21 决议 2026-11-02：核心阶段 HTTP 校验只保留动作形状与域名白名单；notify 域名校验除外：`checkNotifyUrl` 与 ActionType NOTIFY case 随 US-5（第四周）NotifyTools 收尾补齐；`SandboxCheck` 为纯校验接口（动作允不允许），受控执行（execute_code Runner）是扩展阶段另立项，本阶段只做白名单校验） |
| 隐式放行类 | 「当前 Agent 目录隐式放行」（只读）：授权锚点（`ProfileContext` Agent 名、`name`＝目录名启动校验）、匹配期固定步骤、段级比较与平台大小写策略、15 条防回归测试，见 TechnicalSolution.md - `6.7 Sandbox 检查` |
| MCP Client 类 | `mcp-servers.yaml` 解析、`McpClientService` 启动时连接、`tools/list` 拉工具、`McpToolAdapter` 包装成 `AgentOSTool` |
| `AGENT.md` 类 | `ContextLoader` 加载 `.agentos/agents/` 下每个 Agent 的 `AGENT.md` 正文拼接到 system prompt，这部分归 core 不归 tool |
| Agent 定义类 | `AgentLoader.deriveProfile` 从 `AGENT.md` frontmatter 派生 `Profile`（含 `tools` / `mcp-servers` 等字段） |
| Plugin Tool 方式三类 | 一个 `@Tool` 注解 Java Bean 示例跑通（进程内注册、不走 MCP，见 TechnicalSolution.md - `6.5 Plugin Tool 方式三：写 Java Spring Bean`）——DemandAnalysis.md - `13. 验收标准` 功能验收硬项，勿漏 |
| 测试类 | 该能力面的单元测试 + 端到端 Demo 用例（每个 task 的完成标准含测试通过） |

**关键 task 颗粒度**：US-4 的 task 数量较多，几个需要重点拆解的复杂 task：

- **MCP Client 集成**（MCP 协议走 JSON-RPC over stdio——传输层已定案 stdio-only，`spike/008-mcp` README 的 D2 决议；SSE 传输放扩展阶段。连通性与适配已由 spike/008 实测覆盖，见其 README D1-D9）：
  - stdio MCP Client 建议拆几个子 task：连接管理（启动时连接 + 失败跳过，D7）、`tools/list`、`tool/call`、错误恢复（无自动重连、失败返回可重试标识）
- **`SandboxChecker` 完整版**（从 US-2 的简化版扩展到完整版：文件路径白名单 + 当前 Agent 目录隐式放行（只读；授权锚点、匹配期位置、大小写口径与防回归测试清单见 TechnicalSolution.md - `6.7 Sandbox 检查`） + Shell 命令白名单 + 通知域名白名单（`target.kind == NAMED`——URL 解析后目标 host 为域名形式——时命中 `agentos.sandbox.notify.allowed-domains`；`checkNotifyUrl` 与 NOTIFY 动作随 US-5（第四周）NotifyTools 收尾补齐，HTTP 非 GET 域名白名单与 GET 豁免按 US-2 接口先立、第二周补齐）；不做 IP 闸与请求头检查（设计评审 P21 决议 2026-11-02：核心阶段 HTTP 校验只保留动作形状与域名白名单；设计评审 P22 决议 2026-11-02：核心阶段通知校验只保留动作形状与通知域名白名单）；`SandboxCheck` 是纯校验接口（动作允不允许，不建连接、不发请求），`check` 接收 `ParsedTarget` 入参（URL 类动作由 `TargetParser` 解析产出，文件 / Shell 动作由 `ToolExecutor` 直接取 `ParsedTarget.notApplicable()`）；隐式放行随文件路径白名单子 task 一并实现——判定插在文件白名单匹配期内部，单独拆 task 会把同一个方法拆到两个 task 里，建议拆 3 个子 task）

US-4 的 tasks 生成后跑 `/speckit.analyze`。

**验收（Demo 二的零代码 + MCP 能力面）**：每日科技日报

业务方写一个 Agent 目录 `.agentos/agents/daily-tech-digest/`（`AGENT.md` 正文描述任务，`skills/` 软连接绑定公共组稿 Skill），在 `mcp-servers.yaml` 配置新闻聚合 MCP server，Agent 启动后能读 `AGENT.md` 正文、prompt 只出现 Skill 元数据、按需 `read_file` 读 Skill 正文、调 MCP 拉新闻、组稿时体现 Memory 里的用户偏好，整个过程业务方零代码只写了一个目录 + 配置——凑齐 Demo 二的记忆与零代码+MCP 能力面（定时触发与 notify 推送在 US-5（第四周）收尾补齐后，以钟推完整跑通 DemandAnalysis.md - `13. 验收标准`）。

---

### 4.5 US-5：Web Service（核心能力五）

**核心目标**：把 AgentOS 的所有能力通过 REST API 对外暴露，业务系统通过 HTTP 接入。这是 AgentOS 区别于个人助手项目的关键能力。

**涉及的 Maven 模块**：
- `agentos-web`（核心能力五）
- `agentos-storage`（SQLite 持久化层，Session 持久化从内存版升级，并落 `tool_invocations` 和 `llm_calls` 审计表）
- `agentos-cli`（Picocli 13 个命令补全与 `ConfigLoader`——按 TechnicalSolution.md - `10. 项目工程结构`，ConfigLoader 归 cli）
- `agentos-core`（`ContextLoader` 的 Bootstrap 加载补全、`AgentScheduler`）
- `agentos-tool`（定时任务与通知类 task 中 `NotifyTools`、`NotifyChannelAdapter` + `WebhookNotifyAdapter` 的落点模块）

**Spec-Kit 任务拆分思路**：US-5 依赖前 4 个 user story 都完成，是最后实施的 user story，Spec-Kit 拆解的任务密度最高。预期产出的 task 大类：

| Task 类别 | 主要内容 |
|----------|---------|
| Web Service 基础类 | `WebServer` 启动 + virtual thread 配置、`GlobalExceptionHandler`、OpenAPI 文档。实现须对照 docs/design/detail/api.md（请求/响应体、错误码全集、统一失败形状），并随实现交付 api.md - `附录 A：契约测试（T1-T3，随实现交付）` 的 T1-T3 三条契约测试 |
| 8 个 ApiController 类 | Session + Agent + Profile + Memory + Tool + System + NotifyChannel + Schedule（后两个随第四周收尾补齐），每个 Controller 一组端点，**可并行实现** |
| 基础 10 个 REST 端点 + 第四周收尾追加 8 个 | 基础：会话管理 4 个、Agent 调用 1 个、Profile/Memory/Tool 列表 3 个、health/info 2 个；第四周收尾追加 8 个（notify-channels CRUD 4 个、schedules 管理 4 个） |
| 持久化升级类 | Session 从内存版升级到 SQLite——经 core 的 `SessionManager`（底层经 `SessionStore` 接口；storage 侧 `JpaSessionStore` 组合 `SessionRepository` + `SessionMessageRepository` 两仓储，轮原子提交语义不变），会话数据跨重启保留、可查（Web 凭 session_id 续聊），以及 **`tool_invocations` 和 `llm_calls` 审计表的写入——经 core 审计接口落库（`ToolExecutor` / `ProviderService` 调用），不直连仓储** |
| 配置与上下文类 | `ConfigLoader` CLI 侧环境变量与密钥前置校验及脱敏诊断（密钥只从环境变量读取、yaml 只写 `${环境变量名}` 占位符、日志与命令行最多输出前 5 位前缀，运行时配置走 `agentos-core` 不可变配置对象经 `agentos-boot` 绑定，详见 TechnicalSolution.md - `8.8 配置与密钥加载` 与 docs/design/detail/model-config.md），`ContextLoader` 的 Bootstrap 文件加载补全并跟 `PromptBuilder` 集成 |
| CLI 完整版 | Picocli 13 个命令全部实现（新增 `session show --session-id=<SID>` 单查命令，2026-09-21 Session 重构裁决 S4） |
| 工程化类 | Logback + SLF4J 结构化日志 + 错误处理 |
| 定时任务与通知类（第四周收尾补齐） | `AgentScheduler` 第三触发源（Profile `schedules` 字段驱动）、`NotifyTools` 的 `notify` 内置 Tool、`NotifyChannelAdapter` 接口 + `WebhookNotifyAdapter` 实现与 `notify_channels` 注册；`SandboxChecker` 补 `checkNotifyUrl`（NOTIFY，独立 `agentos.sandbox.notify.allowed-domains`，`target.kind == NAMED` 时命中；notify 渠道注册期校验与运行时 `notify` 共用 `TargetParser` + `SandboxCheck`，注册期线上契约见 api.md - `§3.2 收尾 8 个（第四周交付）` 与 api.md - `§4 失败路径契约（errorCode 权威归属表）`——设计评审 P13 决议 2026-11-02：注册只校验协议与通知域名白名单）；`WebhookNotifyAdapter` 使用 `HttpRedirectExecutor` 跟随重定向（上限 `agentos.sandbox.http.max-redirect`；设计裁决 2026-11-03：notify 与 `http_post` 同重定向策略——301/302 不跟随并确定性失败、303 跟随为 GET 取结果页、307/308 保留方法与正文，细则见 TechnicalSolution.md - `6.2 内置 Tool（九个）` 小节）；`scheduled_tasks`/`task_executions` 落库 + `ScheduledTaskStore` 契约（core）/JPA 实现（storage），见 TechnicalSolution.md - `8.5 定时任务（第三种触发源）` / `9.2 SQLite 关系型数据`；另含 scripts/ 最小链路手工演示（`AGENT.md + scripts/` 形态验证，见 TechnicalSolution.md - `12.3 关于 scripts/ 脚本的说明`） |
| 测试类 | 该能力面的单元测试 + 端到端 Demo 用例（每个 task 的完成标准含测试通过） |

> **注意审计表的写入**（constitution 原则六）：`tool_invocations` 和 `llm_calls` 核心阶段就落库，不是只放日志，这样可审计的数据地基 day one 就立起来。这一点 AI agent 容易漏掉（觉得日志够了），task 里要明确。

**关键 task 颗粒度**：US-5 工程量最大。
- 8 个 `ApiController` 可以并行实现（互不依赖；NotifyChannel、Schedule 两个随第四周收尾补齐），每个 Controller 1~4 个端点
- Session SQLite 升级经 core 的 `SessionManager`（底层经 `SessionStore` 接口）：storage 侧 `JpaSessionStore` 组合 `SessionRepository` + `SessionMessageRepository` 两仓储（消息按轮原子提交入库，见 TechnicalSolution.md - `9.2 SQLite 关系型数据` 提交纪律），要小心 Session 状态的迁移
- Bootstrap 加载（`ContextLoader`）跟 `PromptBuilder` 集成时确保不破坏之前跑通的 ReAct 循环

US-5 的 tasks 生成后跑最后一次 `/speckit.analyze`，整个主体开发完成。性能验收按 DemandAnalysis.md - `13. 验收标准`在核心阶段结束时执行（10 个 Agent 4 小时稳定性 + 100 并发 Session 冒烟 + P99 采样 + 内部转发开销采样），完整压测放扩展阶段。

**验收（两个 Demo 的 API 验证面）**：Web Service 完整链路

- 外部系统 `POST /api/v1/sessions` 创建 Session（session_id 随响应返回）、`POST /api/v1/sessions/{id}/messages` 发消息、`GET /api/v1/sessions/{id}` 单查（7 项元数据 + messages 全量）、`GET /api/v1/sessions?cnt=<N>` 列表，完整链路跑通；`DELETE /api/v1/sessions/{id}` 归档端点移扩展阶段，核心阶段无删除 API
- `GET /api/v1/health` 健康检查、`GET /api/v1/info` 查运行信息与 Provider 配置列表（静态清单，非 Provider 状态——状态属扩展阶段，见 DemandAnalysis.md - `1.2 AgentOS 能干什么` 注）、`GET /api/v1/profiles` 列可用 Agent、`GET /api/v1/tools` 查可用 Tool、`POST /api/v1/agents/{name}/invoke` 无状态调用 Agent（响应含最终回复与 sessionId）、`GET /api/v1/memory?agent=<name>` 查长期记忆（agent 必选，user 经 `X-User-Id` 头传入、缺省 `default`，与 TechnicalSolution.md - `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` 同口径），多端点协同完成一次业务流程
- 补齐 `AgentScheduler` 后，两个 Demo 以"钟推"自动运行，需求文档 Demo 一的验收标准"`GET /api/v1/sessions/{id}` 能查到自动触发的最近对话记录"在此验证；同一 Agent 也能通过 `POST /api/v1/agents/{name}/invoke` 手动补跑，验证"人推"和"钟推"复用同一条 `AgentService` 链路（复用的是处理链路、不是 Session——钟推与 invoke 每次触发各自新建会话）

---

### 4.6 实施过程中的协作模式

5 个 user story 的实施过程中有几个跨 user story 的协作要点：

**`/speckit.analyze` 每个 feature 的 tasks 生成后必跑**

检查 spec/plan/tasks 三份 artifact 的跨文档一致性（每个 feature 的 tasks 生成后跑），发现漂移立刻修正，这是 Spec-Kit 防漂移的核心命令，**不能省**。代码层面的漂移不靠它——靠 constitution 人工检查 + 测试兜底。

**AI agent 跑偏 constitution 时主动纠正**

看到 Claude Code 生成的代码不符合 constitution，主动让 AI agent 重读 constitution 改正。AgentOS 最容易被写错的几个点：

| 问题 | 正确做法 |
|------|---------|
| 用了非 JDK 21 特性 | 强制要求 JDK 21 |
| 改了 ReAct 实现方式（依赖 Spring AI 自动执行） | 自实现，tool 被调两次时立刻查这里 |
| 启用了 Spring AI 自动 tool 执行 | 必须禁用，见 constitution 原则四 |
| 把 Tool 又拆成多模块 | 应该合并为一个 `agentos-tool` 模块 |
| Provider 用类型扫描 | 必须用显式 provider name 映射 |
| `AgentLoader`/`AGENT.md` 当成 Tool | Agent 目录应该归 `ContextLoader`，在 core 模块里 |
| 审计表没落库 | `tool_invocations` 和 `llm_calls` day one 写入 |
| 没写测试或测试不跑通就标 task 完成 | 每个 task 验收含测试通过；DemandAnalysis.md - `13. 验收标准`要求每模块端到端测试 |

**跨 task 上下文丢失时回到 spec**

Spec-Kit 把代码拆成多个 task 后，AI agent 实施每个 task 时可能不知道前面任务做了什么，定期让它读当前 feature 的 `spec.md` + `plan.md` + 最近的代码。

**git commit 标记每个 user story 完成**

方便随时回退到稳定状态。

---

## 5. 项目交付物

主体开发完成后 AgentOS 1.0 是一个可演示的最小完整 AgentOS 运行时内核，五大核心能力全部跑通。除了核心代码本身，还有几个交付物：

### 5.1 项目主页

AgentOS 作为开源项目需要一个独立的主页作为对外门面，技术栈用 VitePress 或类似静态站点工具，内容讲清楚 AgentOS 是什么、五大核心能力是什么、怎么快速开始。

### 5.2 Spec-Kit Artifacts 保留

`.specify/` 目录下的 constitution 以及 `specs/` 各 feature 目录下的 spec、plan 在主体开发结束后仍然保留在仓库里，作为社区接力的长期参考。

### 5.3 社区文档

API 参考文档、部署运维手册、贡献者指南这些剩余文档作为社区共建项目，由社区贡献者通过 PR 完成。最小部署文档（满足 DemandAnalysis.md - `13.3 可运维性验收`的 30 分钟单节点部署）随核心阶段交付，完整运维手册归社区。

---

## 6. 增量阶段：手动提示词模式

### 6.1 为什么从 Spec-Kit 切换到手动提示词

主体开发完成后 AgentOS 进入增量阶段。这个阶段的工作性质跟主体开发完全不同：

| 维度 | 主体开发 | 增量开发 |
|------|---------|---------|
| 任务颗粒度 | 大（9 个模块同时建） | 小（加一个 Channel、补一个 Bug） |
| 涉及文件数 | 多（跨模块） | 少（通常 1~3 个） |
| 跨模块协作 | 有 | 通常无 |
| 上下文 | 从零设计 | 已有代码 |

这种工作性质下 Spec-Kit 流程过重，跑一次完整的 constitution + specify + plan + tasks + implement 流程，开销大于单次任务的工作量本身。手动提示词配合 Claude Code 更适合：直接打开 Claude Code 描述要做的事，Claude Code 在已有代码上下文里直接修改，改完跑测试没问题就提 PR，不需要正式的 spec 和 plan artifacts。

### 6.2 增量开发的工作流

增量阶段的典型工作流：

```text
1. 社区贡献者认领一个 issue（主仓库标注 good-first-issue / feature-request / long-term-goal）
2. 本地 fork + clone AgentOS
3. 用 Claude Code 打开项目，跟 Claude 描述要做的改动
4. Claude 在已有代码基础上修改、加测试、跑通
5. 提 PR 到主仓库
6. 项目方 review + merge
```

这个流程不强制走 Spec-Kit，每个贡献者按自己习惯做就行。对要求严格的大 feature 可以选择走 Spec-Kit，但不强制。

### 6.3 跟主体阶段 Spec-Kit Artifacts 的对接

主体阶段产出的 `constitution.md` 以及 `specs/` 各 feature 目录下的 spec、plan 在增量阶段仍作为参考文档保留在仓库里：

- **`constitution.md` 仍然是非协商原则**：社区贡献的代码必须遵守（JDK 21 + Spring Boot、自实现 ReAct、Spring AI 只用一半、Plugin Tool 三档等）
- **`specs/` 各 feature 目录下的 spec 是核心能力的契约**：社区贡献者改某个核心能力时要保证不破坏 spec 里的 acceptance criteria
- **`specs/` 各 feature 目录下的 plan 在主体阶段后基本不再更新**：技术方案文档作为社区参考保留

**新加 user story 的处理方式：**
- 小 feature：直接手动提示词 + PR
- 大 feature（涉及新增 Maven 模块、改 constitution、跨多个核心能力）：由项目方决定是否单独跑一次 Spec-Kit specify → plan → tasks 流程

---

## 7. 风险和注意事项

### 7.1 Spec-Kit 当前局限

Spec-Kit 还在快速迭代，工具本身变化频繁，使用时几个注意点：

| 注意点 | 说明 |
|--------|------|
| **版本锁定** | 实施前锁定 Specify CLI 一个具体版本号，整个主体开发期间不升级，命令名、artifacts 格式、集成方式可能在版本之间变化 |
| **官方文档随时查** | 本文档讲思路 + 节奏，具体命令和安装方式以实施时官方文档为准 |
| **community extension 谨慎用** | Spec-Kit 有 70 多个社区扩展，主体开发期间只用官方核心命令，不引入 extension 增加不确定性 |

### 7.2 实施过程中的常见挑战

| 挑战 | 对策 |
|------|------|
| **AI agent 跑偏 constitution** | 每次跑完 implement 后人工检查，发现偏离立刻让 AI agent 重读 constitution 修正 |
| **跨 user story 的上下文断裂** | 每个 user story 开始前让 AI agent 重读当前 feature 的 `spec.md` + `plan.md` + 最近代码 |
| **`/speckit.analyze` 被跳过** | 把 analyze 作为每 feature tasks 生成后的硬性环节，不能省 |
| **MCP server 集成踩坑** | 连通性与失败模式已由 spike/008 实测覆盖（27 工具注册、坏命令跳过、超时双档，结论 D1-D9）；US-4 实施按其 README 接线即可，遇新坑照该 spike 的留档格式记录 |
| **Java 工程基础是前提** | 实施前确保团队成员对 Spring Boot + Maven + JPA 有基本掌握 |
| **测试被省略** | 每个 task 验收含测试通过，user story 结束跑端到端 Demo 用例 |
| **调试期 LLM 调用成本失控** | 开发期固定用最便宜的 Provider；批量验证用录制回放（stub ChatModel） |
| **US-5 工程量超预算** | 明确降级顺序：OpenAPI 文档完整度等非验收项可后置；CLI 13 命令是 DemandAnalysis.md - `13.1 功能验收`中的硬项、不降级（若需降级须同步调整验收口径），plan review 时锁定 MVP 边界 |

---

## 8. 总结

AgentOS 的 AI 编程实施分两个阶段：

### 8.1 主体开发阶段（Spec-Kit）

已有的需求文档 + 技术方案喂给 Spec-Kit，转成 constitution + `specs/` 各 feature 目录下的 spec、plan + tasks 等 artifacts。准备阶段先备好 constitution，各 feature 的 spec/plan 随实施逐个补齐（每个 user story 轮到时各跑一轮 specify→plan→tasks），然后按 5 个 user story 的依赖关系顺序实施：

```text
US-1 → US-2 → ┌─ US-3 ─┐ → US-5
               └─ US-4 ─┘
```

每个 user story 完成后有可验证成果（相邻 user story 可合并演示），整体对应 DemandAnalysis.md - `13. 验收标准`的 2 个验收 Demo（每日天气、每日科技日报）。

### 8.2 增量阶段（手动提示词 + Claude Code）

小颗粒度增量不适合 Spec-Kit 完整流程，社区贡献者用 Claude Code 直接在已有代码上做改动，主体阶段产出的 constitution + spec 作为长期参考保留。

---

**Spec-Kit 跟 AgentOS 的契合度很高**：纯 greenfield、medium 规模（9 个模块）、需求清晰、AI agent 协作、方法论场景，每条都对得上。

**核心策略是已有文档喂给 Spec-Kit，不重写**。AgentOS 已经投入了完整的业界调研 + 需求文档 + 技术方案，这些是 Spec-Kit 的最佳输入。**关键是喂的是最新版文档**：模块是 9 个不是 11 个，constitution 要包含"Spring AI 只用一半"、"审计 day one 落库"这些新决策，否则 Spec-Kit 生成的 plan 会按旧结构走偏。
