# AgentOS 技术方案

本文档定义 AgentOS 的技术方案，回答 How 的问题。前置阅读《项目篇 AgentOS 业界调研》和《AgentOS 需求文档》。本文档以需求文档定义的五大核心能力（对接 LLM、ReAct 循环、Memory 记忆、Plugin Tool、Web Service）为骨架展开，每个模块只给职责和功能说明，不展开代码细节。代码层面的实现细节在研发阶段补充。

> 承接需求文档的定位判断：核心阶段交付的是 AgentOS 的运行时内核，能力上对齐业界开源 Agent OS 的基础层；让 AgentOS 成为真正企业级 AgentOS 的治理层（多租户、SSO、完整审计、Tool 治理）在扩展和社区阶段补齐。本技术方案只覆盖核心阶段的运行时内核，并在架构上为治理层预留扩展点。

> **文档结构提示：** 全文分三部分。第一部分（第 1-10 章）是**底座**——让任意 Agent 都能可靠运行的引擎、能力和支撑设施，本身不是某个具体的业务 Agent。第二部分（`11. 定义一个 Agent：一个目录 + Web Service`）讲底座之上怎么真正**定义一个业务 Agent**（Agent 目录的 `AGENT.md` 正文定义做什么，frontmatter 派生 `Profile` 决定怎么跑，Web Service 是对外的定义入口）。第三部分（第 12-15 章）是两部分放到一起之后的整合验证、实施节奏和收尾。

---

# 第一部分：底座（AgentOS 内核）

## 1. 方案概述

AgentOS 是一个 **Spring Boot 3.x** 单体应用，跑在 **JDK 21** 上，基于 **Spring AI 官方模型 starter** 做 LLM 调用（MiniMax 走原生 starter `spring-ai-starter-model-minimax`，`spike/007-react-loop/README.md` 第二组 D5 实测定案；Spring AI Alibaba 只以 BOM 参与版本对齐），自己实现 **ReAct 循环** 作为 Agent 核心。整个 AgentOS 是一个可执行 JAR，单二进制部署，扩展阶段引入 **GraalVM Native Image** 进一步压缩启动时间和内存占用。

> **技术栈选型一句话总结**：JDK 21 + Spring Boot 3.x + Spring AI 官方 starter（SAA BOM 管版本）+ 自实现 ReAct 循环 + SQLite + Picocli 命令行。

### 1.1 关键技术决策

需求文档定义了五大核心能力，下面统一列出 7 个关键决策的取舍。先用一张表速览，再逐条展开。

| # | 决策 | 选择 | 理由 |
| --- | ------ | ------ | ------ |
| 1 | ReAct 循环 实现方式 | 自实现，不依赖 Spring AI Agent 抽象 | 完全可控，保留未来定制循环行为的空间 |
| 2 | Spring AI 使用边界 | 只用 Provider 抽象 + 协议转换 + `@Tool` schema 生成，禁用自动 tool 执行 | 避免 tool 被调两次，ReAct 循环完全由 AgentOS 自己掌控 |
| 3 | 执行模型 | 同步阻塞 + Java 21 virtual thread | 直观简洁，无需响应式编程，单节点撑高并发 |
| 4 | Tool 注册机制 | **`AgentOSTool`** 接口抽象（内置 Tool 直接实现、MCP 经适配器包装）加 `@Tool` 注解扫描（仅方式三） | 统一内置 Tool 和 MCP Tool 接口，ReAct 循环不感知 Tool 来源 |
| 5 | HTTP 服务层 | Spring MVC + Java 21 virtual thread | 同步直观，单机撑千级并发，扩展阶段 `SseEmitter` 支持流式 |
| 6 | Sandbox 策略 | 接口先行：`SandboxCheck` 接口 + `SandboxChecker`（应用层 Path/Pattern 白名单）实现，扩展阶段按容器→microVM 演进 | `SecurityManager` 在 JDK 17 起废弃、JDK 21 已不可用，与 JDK 21+ 要求冲突；接口独立于白名单实现，未来换重隔离方案不用改调用方 |
| 7 | 持久化方案 | SQLite + Spring Data JPA + `MEMORY.md` 文件 | 单二进制，审计表 day one 写入，避免后期从日志反解析返工 |

#### (1) 决策一：自己实现 ReAct 循环

Spring AI 负责 LLM 调用、Function Calling 的协议格式转换、Provider 抽象这些底层工作，ReAct 循环 自己写，保证 Agent 核心完全可控，也保留未来定制循环行为的空间。

#### (2) 决策二：明确划清 Spring AI 的使用边界

这是最容易埋 bug 的地方，单列为一条决策。Spring AI 自身带有一套完整的 tool calling 自动执行机制（能自动执行 tool 再把结果回灌给模型）。

AgentOS **不使用**这套自动执行，只用 Spring AI 的两件事：

- 一是 Provider 抽象和向各家 LLM 的协议转换
- 二是 `@Tool` 注解的 JSON Schema 生成

Tool 的实际调度和执行完全由 AgentOS 自己的 **`ReActLoop`** 加 **`ToolExecutor`** 控制。换句话说，Spring AI 在 AgentOS 里只做协议适配器和 schema 生成器，不做循环引擎。研发时必须禁用 Spring AI 的自动 tool 执行，否则会出现 tool 被调两次的问题。禁用经**结构化强制**（设计评审 Q2 决议，2026-09-14）：全工程只允许经一个工厂方法构造 `ToolCallingChatOptions`，`internalToolExecutionEnabled(false)` 硬编码在工厂内，并配套"tool 永不被 Spring AI 自动执行"的防回归测试；工厂类与测试的落位见各阶段实施计划。

#### (3) 决策三：同步执行模型

核心阶段采用同步阻塞执行模型，跟 Spring MVC 一致。一次消息从进来、ReAct 循环 执行、Tool 调用、Provider 调用到最终响应返回，全程同步。这跟 Java 21 的 virtual thread 配合得很好，单节点支撑高并发不需要响应式编程。扩展阶段引入流式输出（SSE）和异步 Tool 调用。

#### (4) 决策四：Tool 注册机制以 `AgentOSTool` 抽象层为主干

内置 Tool 直接实现 `AgentOSTool` 五方法接口（方法清单见 `6.1 AgentOSTool 抽象`；schema 手写 JSON text block、`sandboxActions` 无默认实现，漏实现编译期报错——设计评审 Q9 决议，2026-09-14），MCP Tool 经适配器包装（见 `6.4 Plugin Tool 方式二：自己写 MCP server`）；Spring AI 的 `@Tool` 注解只承载方式三——为业务方 Java Bean 生成 JSON Schema、扫描后包装注册。三路工具统一成 `AgentOSTool` 实例，ReAct 循环不感知 Tool 来源。注解的确切名称和用法以采用的 Spring AI 版本为准，研发前需对当前版本核实。

#### (5) 决策五：HTTP 服务层用 Spring MVC 加 Java 21 virtual thread

同步直观的代码加 virtual thread 的高并发能力，单机轻松撑住几千并发（按 DemandAnalysis.md - `8.1 性能` 目标 100 并发的 10 倍余量论证，见 `14. 性能和可扩展性考虑`）。扩展阶段要 SSE 流式返回时，Spring MVC 的 `SseEmitter` 也能支持。

#### (6) 决策六：Sandbox 先定接口，核心阶段只填一档实现

隔离强度和开销是一个跷跷板，从轻到重依次是应用层白名单校验、容器隔离（namespace + cgroups + seccomp）、microVM（Firecracker / Kata / gVisor）、完整虚拟机或物理隔离。为了不让核心阶段的实现选择绑死未来的架构，先抽象出一个 `SandboxCheck` 接口，表达"在受控环境里执行一个动作"这个意图，不携带任何一档实现特有的概念（不出现"容器镜像""VM 配置"字样）。核心阶段只实现 `SandboxChecker` 这一档：文件路径白名单（glob）、Shell 命令白名单（可执行文件绝对路径精确匹配）、HTTP 域名白名单（GET 按方法豁免）、通知渠道独立域名白名单（`agentos.sandbox.notify.allowed-domains`，第四周随通知交付，出处 DemandAnalysis.md - `5.6 Tool 体系（核心能力四：让 Agent 能干事）`、详见 `6.7 Sandbox 检查`），在应用层做校验，不使用 Java `SecurityManager`（它在 JDK 17 起已废弃、JDK 21 已不可用，与本项目 JDK 21+ 要求冲突）；核心阶段不做 IP 级校验、也不对请求头做策略校验（设计评审 P21 决议 2026-11-02），HTTP 重定向由执行层显式循环跟随。MCP Tool 与 @Tool Bean 两类 Plugin Tool 不经 SandboxChecker 校验，治理边界详见 `6.7 Sandbox 检查`（设计评审 Q5③ 决议，2026-09-14）。扩展阶段按信号驱动升级：出现"要跑不可信代码或要多租户"时上容器隔离；出现"要跑完全不可信代码或要规模化多租户"时上 microVM。`SandboxCheck` 是纯校验接口（策略层：动作允不允许）；容器/microVM 级受控执行（执行层：在隔离环境里跑动作）是扩展阶段另立的 `execute_code` Runner 接口——校验与执行分离，各自演进互不绑死。核心阶段仅保留前述文件路径、Shell 命令、HTTP 域名、通知渠道四类白名单校验，其部署前提与取舍说明见 `6.7 Sandbox 检查`。

#### (7) 决策七：持久化用 SQLite 加 Spring Data JPA，Memory 长期记忆用 `MEMORY.md` 文件

默认 Markdown 档；接口预留 `memory.backend` 切换，SQLite/Mem0 档扩展阶段补齐（见 `5. 核心能力三：Memory 三层记忆`）。Agent 目录放 `.agentos/agents/`，Session、Tool Invocation、LLM Call 落 SQLite。其中审计相关的 `tool_invocations` 和 `llm_calls` 两张表，从核心阶段就开始写入（查询接口先不做，放扩展阶段），让可审计这个差异化能力的数据地基在 day one 就立起来，避免后期从日志反解析返工。完整的向量检索方案在扩展阶段升级（详见 `9. 数据持久化`）。

### 1.2 整体技术栈

AgentOS 的完整技术栈：

1. **JDK 21** 加 **Spring Boot 3.x**（virtual thread 处理高并发）
2. **Spring AI** 官方模型 starter（LLM Provider 抽象与协议转换；MiniMax 走原生 starter，`spike/007-react-loop/README.md` 第二组 D5）加 **Spring AI Alibaba BOM**（只做版本对齐，不用其 connector）
3. 自实现 **ReAct 循环**（Agent 核心循环）
4. **Spring MVC**（HTTP API 服务层）
5. **Picocli**（命令行工具）
6. **SnakeYAML**（AGENT.md frontmatter 的 YAML 解析）
7. **SQLite** 加 **Spring Data JPA**（Session、审计和元数据持久化；SQLite 无官方 Hibernate 方言，方言包 `org.hibernate.orm:hibernate-community-dialects` 引入、版本随 Spring Boot BOM 的 `hibernate.version` 托管，见 `9.2 SQLite 关系型数据`）
8. **MCP Java SDK**（MCP Client 集成；引入方式已由 `spike/008-mcp` 实测定案：经 `spring-ai-mcp`（1.1.2，版本由 spring-ai-bom 管理）传递引入 `io.modelcontextprotocol.sdk:mcp:0.17.0`，`spring-ai-starter-mcp-client` 不引入，见 `spike/008-mcp/README.md` 的 D1/D6 决议）
9. **Logback** 加 **SLF4J**（结构化日志）
10. **Micrometer** 加 **Prometheus**（指标采集，扩展阶段）

---

## 2. 整体架构

AgentOS 的整体架构按"五大核心能力加支撑模块"组织。五大核心能力是 AgentOS 运行时内核的主体，支撑模块是让这些能力跑起来需要的工程基础设施。

整体上，AgentOS 是一个 Spring Boot 单体应用，对外有两个人工触发入口，加一个内部自动触发入口：

1. **CLI Channel** 用于本地交互和调试，**Web Service** 用于业务系统通过 REST API 集成，这两个是"人推"；**`AgentScheduler`**（`8.5 定时任务（第三种触发源）`）按 cron 到点自动发起调用，是"钟推"。三个入口的消息最终都汇入同一个引擎，`AgentService` 作为统一入口不区分消息从哪个入口来。
2. 引擎是 **ReAct 循环**，它是整个系统的中枢，负责把"接收消息、组装 Prompt、调用 LLM、执行 Tool、回填结果、继续推理"这条链路驱动起来。引擎自己不直接干活，而是调度三块能力：
   1. **Provider** 负责 LLM 调用并向外对接各家大模型 API
   2. **Memory** 负责会话和长期记忆——会话记忆落 SQLite，长期记忆默认落 `MEMORY.md` 文件（按 `<Agent>/<user>/` 分档，见 `5.1 模块组成`）
   3. **Tool** 负责工具执行并通过 MCP Client 向外对接外部 MCP server

这三块能力之下是存储层，Session 和审计数据落 SQLite，Profile、Bootstrap、长期记忆 `MEMORY.md`、Skill 这些数据落文件系统。

这个架构有两个要点：

1. 所有能力收敛到一个引擎、两类存储（SQLite + 文件系统）、一个进程内，符合"单二进制、装好就跑"的定位，外部依赖（LLM 厂商 API、外部 MCP server）都在应用边界之外，AgentOS 自身不绑定任何一家。
2. 引擎和能力之间、能力和外部之间都通过抽象接口解耦，这让扩展阶段加新 Channel、新 Provider、新 Tool 时只需在边缘扩展，不动核心引擎。

![AgentOS 整体架构：接入层→Agent 层→引擎层→能力层→存储层](imgs/docs-architecture-light.svg)

### 2.1 分层视图

从上到下分五层。五层的分类维度并不完全相同，先声明清楚：**接入层、引擎层、能力层**是运行时消息处理路径（一次调用的执行次序，消息自上而下流经）；**Agent 层**是静态定义来源——消息不流经它，引擎组装 prompt 时经 `ContextLoader`/`AgentLoader` 从 Agent 目录取内容（见 `8.2 Profile 配置` / `8.3 上下文加载（Bootstrap + AGENT.md 正文）`）；**存储层**是持久化地基（Session、审计数据与 Agent 定义、记忆等文件的落盘处）。

1. **接入层**（CLI Channel、Web Service 的 REST API、`AgentScheduler` 定时触发），负责消息进出；钟推只进不出，其结果出口见本章末"简化成一句话"与 ``6.8 通知推送（`NotifyTools`）``。
2. **Agent 层**（`.agentos/agents/` 下的 Agent 目录：`AGENT.md` 正文定义做什么、frontmatter 定义怎么跑），是业务 Agent 的定义处；定义被底座使用由 core 侧的加载派生承担——`AgentLoader` 把 frontmatter 派生成 Profile（`8.2 Profile 配置`），`ContextLoader` 每迭代现读 `AGENT.md` 正文、Bootstrap 与 Skill 元数据供给引擎（`8.3 上下文加载（Bootstrap + AGENT.md 正文）`）。
3. **引擎层**（`ReActLoop`、`PromptBuilder`、`ToolExecutor`），是 Agent 的大脑。
4. **能力层**（Provider、Memory、Tool），给引擎提供 LLM 调用、上下文、执行能力。
5. **存储层**：Session 与审计数据落 SQLite（agentos-storage，见 `9.2 SQLite 关系型数据`）；Agent 目录、Skill、长期记忆 `MEMORY.md`、Bootstrap 这些数据落文件系统（见 `9.3 文件系统数据`）。

`AgentService` 未列入引擎层：它是接入层与引擎层之间的统一编排入口，三种触发源的消息在此收口，依次绑定 ProfileContext（Profile 与 user）、驱动 ReAct 循环、持久化 Session（职责见 `4.2 模块组成`）。

配置与密钥加载不在五层清单内，按三层分工承载：`application.yaml` 的 AgentOS 自有配置由 `agentos-core` 不可变配置对象经 `agentos-boot` 绑定，`Spring` / `Spring AI` 原生属性沿用框架绑定，MCP 凭证占位符解析归 `agentos-tool` 的 `McpClientService`，`agentos-cli` 的 `ConfigLoader` 承担 CLI 侧环境变量与密钥前置校验、脱敏诊断及纯文件命令配置自检，详见 `8.8 配置与密钥加载`。

### 2.2 五大能力之间的关系

五大能力不是平行的功能模块，它们之间有明确的协作关系：

- **ReAct 循环（能力二）** 是引擎，负责把"用户消息到 LLM 思考到 Tool 执行到结果回填到继续"这件事跑起来。
- **Provider（能力一）** 给 ReAct 循环提供 LLM 调用能力，每迭代思考都要调一次。
- **Memory（能力三）** 给 ReAct 循环提供上下文，每次组装 prompt 时提供长期记忆（会话历史由 `PromptBuilder` 独立注入，见 `4.2 模块组成` / `5.3 Memory 注入到 system prompt`）。
- **Tool（能力四）** 给 ReAct 循环提供执行能力，LLM 决定调哪个 Tool 后由 `ToolExecutor` 负责执行（含 Sandbox 校验，见 `4.2 模块组成` / `6.7 Sandbox 检查`）。
- **Web Service（能力五）** 是这套内部能力的对外出口，把前四个能力包装成 REST API 供业务系统集成，它不参与 Agent 内部循环，而是循环的触发入口和结果出口之一（另外两个入口是 CLI Channel 和 `AgentScheduler` 定时触发，见 `8.5 定时任务（第三种触发源）`）。

> **简化成一句话**：Provider、Memory、Tool 三个能力供养 ReAct 循环这个引擎；引擎跑出的结果，人推场景经 CLI、Web Service 原路返回，钟推场景无人等待响应、由 Agent 调 `notify` 主动推送（见 ``6.8 通知推送（`NotifyTools`）``）。

---

## 3. 核心能力一：对接 LLM（Provider 抽象）

LLM 调用的复杂度都被 **Spring AI 官方 starter** 吸收掉了。AgentOS 在其上做一层薄包装，把 Spring AI 的 `ChatModel`（按 provider name 显式映射，见 `3.2 Provider 名到 ChatModel 的显式映射`；调用时可经 `ChatClient` 封装使用）转成 AgentOS 内部的 **`ProviderService`** 抽象。Provider 接入优先用 Spring AI 官方 starter（MiniMax→minimax starter、智谱→zhipuai starter，`spike/007-react-loop/README.md` 第二组 D5/D8）；官方没有 starter 的 Provider 才经 OpenAI 兼容腿显式构造接入（兜底模式，`spike/007-react-loop/README.md` 第二组 V9）。

### 3.1 模块组成

#### (1) `ProviderService` 模块

职责是统一管理所有 LLM Provider，对 ReAct 循环屏蔽不同 LLM 厂商的差异。ReAct 循环调 LLM 时传入 Profile 和 Prompt，`ProviderService` 按 Profile 配置选对应的底层 `ChatModel` 完成调用；`Profile` 声明了 `provider.temperature` 时，每次 LLM 调用在全工程唯一的 `ToolCallingChatOptions` 工厂方法内与 `model` 同处带上该温度参数（`temperature` 可空，为 `null` 时不带该选项，采用 Provider 侧两级默认——先取 `application.yaml` 该 Provider 缺省 options，未配则取服务端默认；启动期不校验数值范围，越界由调用期 Provider 报错按 `4.3 关键设计点` 的 (5) 处置；扩展阶段 `generate` 无 `Profile`，不带温度）。每次 LLM 调用同时落 `llm_calls` 审计表（Provider、模型、token 用量、耗时；拿不到用量数据时 token 列落 NULL 而非 0——0 是实测为零、NULL 是拿不到，审计表不造数，设计评审 Q8 决议口径，见 DemandAnalysis.md - `10. 数据模型` 注）；失败的调用与总超时打断前已完成的调用照常落库；写入次数与失败处置见 `4.3 关键设计点` 的 (5)。（2026-11-11 复核：维持现有指针；审计是旁路，写入失败不改变业务结果。）人推、钟推与 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器`` 的 `generate` 写入点统一在本模块，与 `tool_invocations` 由 `ToolExecutor` 落库对等（见 `4.2 模块组成`）。`ReActLoop`（core）发起的每次 LLM 调用经 core 定义的 LLM 调用接口，本模块 `ProviderService` 实现该接口（`ChatModel` 显式映射与 `llm_calls` 审计落库职责不变）；`ProviderService` 同时实现 `agentos-core` 的 `ProviderCatalog` 元数据读契约（已启用 Provider 清单、缺省模型、可用模型清单来自 `agentos-core` 不可变配置对象 `AgentOSProviderProperties` 的派生投影，结构上不含 api-key，见 `8.8 配置与密钥加载`，供 `SystemApiController` 的 `GET /api/v1/info` providers 段、`ProfileApiController` 的 `GET /api/v1/profiles` 缺省模型解析、`AgentLoader` 模型清单校验与 CLI `agentos provider list` 取用）——两接口契约归 `agentos-core`、实现归本模块（与 `10. 项目工程结构` 的「`agentos-provider`」行同口径）。

#### (2) Function Calling 适配模块

职责是把 AgentOS 内部的 **`AgentOSTool`** 抽象转成 Spring AI 的工具调用格式。Spring AI 已经做好了向各家 LLM 协议的转换（OpenAI tools、Anthropic tools、Gemini function declarations），AgentOS 不需要关心每家协议的差异。注意这里只用 Spring AI 的格式转换，不用它的自动执行（见 `(2) 决策二：明确划清 Spring AI 的使用边界`）。ToolCallback 的自适配归 agentos-tool（见 `6.4 Plugin Tool 方式二：自己写 MCP server`；2026-10-15 E4 裁决，取"归 agentos-tool"案）。

#### (3) Provider 配置模块

通过 `application.yaml` 配置 Provider 的连接参数：API key 一律只写 `${环境变量名}` 占位符，真实密钥只存仓库外脚本 `~/.agent-os-poc/script/agent-os-env.sh`（source 加载），禁止明文进配置文件、完整进日志或命令行（debug 最多前 5 位前缀）；base URL 非敏感、可直接明文写 yaml，但 OpenAI 兼容腿必须不带 `/v1`——Spring AI 的 `OpenAiApi` 会自动追加 `/v1/chat/completions`，带了会 `/v1/v1` 双写 404（直接写 `https://api.minimax.cn`）。Spring AI 自动配置根据 yaml 创建对应的 `ChatModel` Bean（环境变量 Provider 命名规则、导出变量清单与 Spring AI 属性对照，详见 docs/design/detail/model-config.md）。**响应文本后处理边界（决策记录）：** 核心阶段不对模型思考标签做后处理——`ProviderService` 原样透传模型返回的文本，不剥离 `<think>` / `</think>` 一类思考内容标签。已知现象（model-config.md - `5.4 MiniMax 工具调用与思考标签（写实验代码要用）` 实测）：MiniMax-M3 走 OpenAI 兼容端点时思考内容默认混在返回正文里；当前默认组合（MiniMax 原生腿 + MiniMax-M2.7）是否发生未实测。W1 实施期用默认组合实测输出形态，再决定是否引入剥离与剥离落点；若引入，落点在本模块出口、按 Provider 配置生效。挂账见 DemandAnalysis.md - `12. 风险与未决事项`。

注意：显式 new 出来的 ChatModel 不吃 `spring.ai.retry.*` 配置（那只注入自动配置创建的 Bean），显式构造的实例必须显式传 RetryTemplate（`spike/007-react-loop/README.md` 第二组 D6 实证）。重试基线（核心阶段）：**禁用框架级 LLM 自动重试**——自动配置通道在 application.yaml 显式设 `spring.ai.retry.max-attempts=1`（不设则 Spring AI 默认 10 次尝试 + 退避最长 3 分钟，重试链会把 `7.4 关键设计点` 的 llm 档 60s 预算撑穿）；显式构造通道所说的"受控 RetryTemplate"即单尝试模板（无退避重试）。LLM 调用失败直接报错进 ReAct 循环、由模型决定下一步，框架级自动重试（指数退避）归扩展阶段，与 Tool 调用重试同口径（DemandAnalysis.md - `8.2 可靠性`）。

![Provider 架构：ReAct 循环 → ProviderService → 显式映射的 ChatModel → 各家 LLM API](imgs/docs-provider.svg)

### 3.2 Provider 名到 ChatModel 的显式映射

这是一个需要讲清楚的关键点。配多个 Provider（openai / anthropic / minimax starter）时，Spring 容器里会有多个 `ChatModel` Bean。仅靠"扫描容器里所有 `ChatModel`"无法可靠区分哪个是 deepseek、哪个是 kimi，因为 Bean 类型相同、Bean name 未必等于 provider name。

AgentOS 的做法是维护一份显式的 **provider name 到 `ChatModel` 的映射**，而不是靠类型扫描自动来。

具体是在 Provider 配置里为每个 Provider 声明唯一的 provider name（现行四个 Provider：`openai` / `anthropic` / `minimax` / `zhipu`；`deepseek`、`kimi` 为将来新增预留），`ProviderService` 启动时按这个 name 建立映射表，Profile 通过 provider name 引用。这样多 Provider 并存时不会有歧义。

#### (1) Model 清单是配置不是代码

支持的 Provider / Model 集合不写死在代码里，由 `application.yaml` 的 `agentos.providers.<name>` 声明启用哪些 Provider 及其 `default-model` 与 `models` 清单（由 `agentos-boot` 经 `Spring Boot` `Binder` 扁平绑定为 `agentos-core` 不可变配置对象 `AgentOSProviderProperties`——结构不含 api-key，强制校验 `models.contains(defaultModel)`，`default-model` 与 `spring.ai.<provider>.chat.options.model` 同取 `${<PROVIDER>_DEFAULT_MODEL}`，`models` 支持 YAML 列表或逗号分隔 `${<PROVIDER>_MODEL_LIST}`，且 `ProviderService` 启动期核对本对象键集与已装配 `Map<provider 名, ChatModel>` 键集一致，见 `8.8 配置与密钥加载`），启动时从环境变量读取各 Provider 的 api-key、缺省 model（`*_API_KEY` / `*_DEFAULT_MODEL` / `*_MODEL_LIST`，见 docs/design/detail/model-config.md）；base-url 明文写 application.yaml，`*_BASE_URL` 环境变量不直接映射给 Spring AI——Spring AI 自动追加协议路径，且 OpenAI 兼容腿与 MiniMax 原生腿的 `*_BASE_URL` 值带 `/v1`，直接映射会 `/v1/v1` 双写 404（口径见 model-config.md - `2.3 导出的环境变量 → Spring AI 属性对照`；`*_BASE_URL` 的用途仅供 curl / OpenAI SDK 等非 Spring AI 工具，见 model-config.md - `4.3 非 Spring AI 工具（OpenAI SDK、curl、Python）`），据此装配出 `Map<provider 名, ChatModel>`——配置里没启用的 Provider 不进映射表，新增 Provider 加配置与四元组、不动映射代码。模型名拼写的校验由 `AgentLoader` 启动校验执行（见 `8.2 Profile 配置`），运行时热路径不重复校验。

#### (2) 装配机制已经 spike 实测（spike/007-react-loop，第二组 V5 四键并存）

两条装配通道——有 Spring AI 官方 starter 的 Provider 走自动配置（`@Qualifier` 按 Bean 名注入，Bean 名以容器实测为准，如 `openAiChatModel` / `miniMaxChatModel`）；同协议多实例或无官方 starter 的厂商走显式构造（builder 造 `OpenAiApi` + `ChatModel`，在注册表方法体内局部构造、不注册独立 Bean，防 `@ConditionalOnMissingBean` 令自动配置退位；显式构造的实例必须显式传受控 RetryTemplate——核心阶段基线为单尝试不重试，见 `3.1 模块组成`，另见 007 README 第二组 D6）。样例代码见 spike/007-react-loop/README.md 第五节与第二组代码的 ProviderRegistry。"**显式映射、不靠类型扫描**"这个原则经两组实测守住，否则多 Provider 跑不起来。`ProviderService` 实现 core 的 `ProviderCatalog` 元数据读契约（已启用 Provider 清单、缺省模型、可用模型清单——均为上述配置的派生投影，不含 api-key；与 `10. 项目工程结构`（provider 行）同口径）。

### 3.3 关键设计点

**核心阶段不做 fallback 和 hedge racing。** Provider 故障时直接报错给 Agent。fallback 链路、circuit breaker、hedge racing 放扩展阶段，通过 Profile 的 `fallback` 字段声明备用 Provider。

**成本透明在核心阶段做基础版。** 每次 LLM 调用记录 token 使用量、Provider、模型，写入 `llm_calls` 表（见 `9. 数据持久化`）。扩展阶段做完整的成本聚合和 Web 看板。

---

## 4. 核心能力二：ReAct 循环

ReAct 循环是 AgentOS 最核心的一段代码。输入一条用户消息，输出 Agent 的最终响应，中间可能调用若干次 LLM 和若干次 Tool。

### 4.1 ReAct 循环 算法

ReAct 是 **Reason** 加 **Act** 的简称。算法步骤：

1. 接到用户消息追加到 Session 对话历史
2. 组装 Prompt（按 `4.2 模块组成` 的五部分：system prompt 加 Bootstrap 加 Memory 注入加对话历史加可用 Tool 列表）
3. 调用 LLM Provider 获取响应
4. 如果响应**没有** Tool 调用，返回最终响应
5. 如果**有** Tool 调用，AgentOS 执行 Tool 并把结果作为 tool 消息追加到对话历史
6. 回到组装 Prompt 步骤继续循环
7. 达到最大迭代次数（默认 10 次）强制收尾——不是报错，收尾语义见 `4.3 关键设计点`

![ReAct 循环：Reason → Act → Observe，循环直到无工具调用或达到最大迭代次数](imgs/docs-react-loop-detail.svg)

### 4.2 模块组成

#### (1) `ReActLoop` 模块

Agent 的核心循环引擎。输入 Session 和用户消息，输出最终响应。内部维护当前迭代次数，经 core 的 LLM 调用接口（`ProviderService` 在 provider 模块实现）调 LLM，调用 `ToolExecutor` 执行 Tool，把每次迭代的响应和工具结果累积到 Session 对话历史。核心循环逻辑精简，约数十行 Java，不依赖 Spring AI 的 Agent 抽象，让实现者完整掌握 Agent 的工作机制。

#### (2) `PromptBuilder` 模块

组装每次 LLM 调用的 Prompt。按五部分顺序拼接：

1. system prompt（若 Profile 声明了非空白 `identity.prompt`，由 `PromptBuilder` 从当前 `Profile` 按字面文本整段拼在最前，与 `AGENT.md` 正文之间空一行；未声明或裁去空白后为空串时仅含正文——两者不互斥、`identity.prompt` 不假设人格内容且不解析占位符；`AGENT.md` 正文由 `ContextLoader` 提供，含当前 Agent 已绑定 Skill 的 name/description/本地路径（由 ContextLoader 拼入，见 `8.3 上下文加载（Bootstrap + AGENT.md 正文）`）；末尾附当前日期时间——LLM 自己不知道今天几号，定时场景的"今天"全靠这一行）
2. Bootstrap 文件（缺省为 `.agentos/bootstrap/` 下的 AGENTS.md、SOUL.md、USER.md 三份，显式声明时按 `Profile.bootstrap` 列表替换、空列表即零份，由 `ContextLoader` 按列表加载到系统提示词，见 `8.3 上下文加载（Bootstrap + AGENT.md 正文）`）
3. Memory 注入（**仅长期记忆**：核心记忆区加归档记忆区，经 core 的 `LongTermMemoryView` 接口（`MemoryService` 在 memory 模块实现）提供；会话历史不在此段，由第 4 段独立注入一次——`MemoryService` 的会话记忆职责只服务于 Session 读写，不重复进 prompt）
4. 对话历史（会话侧 `SessionManager` 已按 `max-history-turns` 轮边界截取的 Session messages）
5. 当前 Profile 可用的 Tool 列表（按 Function Calling 格式；列表经 core 的 `ToolCatalog` 接口组装，`ToolRegistry` 在 tool 模块实现该契约）。组装 prompt 走固定的三步，顺序不能换：① 取列表；② 按当前 Profile 过滤——`tools` 非空时取该列表内的裸名，`tools` 为空时取全部 `BUILTIN` 与 `BEAN`，`mcp-servers` 声明的 server 按 `sourceName` 整组并入；③ 逐名查找取工具与 `getInputSchema()`。第 ② 步过滤用的当前 Profile 取自 `ProfileContext`（`AgentService.process` 入口绑定）。列表侧的过滤是描述符上的纯投影，不进入注册表的登记项（子集不是登记字段），**归 `PromptBuilder`（`agentos-core`）**。第 ③ 步查找为空时跳过该工具、记 WARN、继续组装，不中断、不回落全量；该分支按防御路径保留：子集由过滤与查找两侧按同一个 `Profile` 对象现算，覆盖登记只替换 `ProfileRegistry` 索引、不动在飞轮绑定的旧对象，工具没有注销路径，逻辑上不出现该空值。

#### (3) 相邻同角色合并（同会话并发裁决，2026-09-25）

组装对话历史时合并相邻同角色消息——user+user、assistant+assistant 内容拼接；tool 行永不合并（OpenAI 协议腿每条 tool 消息须独立携带 `tool_call_id`，合并即丢配对）。合并只作用于 prompt 注入视图，存储行不动。起因：轮级原子穿插（见 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）`）与客户端重试残留使连续 user 行成为常态产物；官方 Anthropic Messages API 对连续同角色为合并、不报错（文档原句 "Consecutive `user` or `assistant` turns in your request will be combined into a single turn"，2026-09-25 查证），未实测的是 MiniMax /anthropic 兼容层——组装侧合并保证三条协议腿行为一致、不赌兼容层宽容度；W1 实测挂账见 DemandAnalysis.md - `12. 风险与未决事项`。

#### (4) `ToolExecutor` 模块

执行 LLM 返回的 Tool 调用请求。从 `ToolRegistry`（经 core 的 `ToolCatalog` 接口）找到对应 Tool，查找缺失的失败处置如下：查找只返回空 `Optional`；把「没有」翻译成失败结果的是 `ToolExecutor`。**产出者与取值**——`ToolExecutor` 构造 `ToolResult.success=false`、`retryable=false`，与 ① schema 校验失败、④ 白名单拒绝同档的确定性失败，重试不改变结果；**失败文案**——固定为「工具不存在或不在当前 Agent 可用列表内（不可重试）」；**成因的可见性**——两种成因（注册表无此名 / 在注册表但不在当前子集）共用同一条失败处置，不分别表达，`ProfileContext` 为空时并入「没有」，同样走这条处置，成因区分只由 `ToolRegistry` 的查找实现写 DEBUG 日志，不进 `metadata`、不进 `error_message`；**不中断本轮**——失败结果回喂模型、ReAct 循环继续、ReAct 迭代计数照常，不产生 API 错误码（api.md - `§4 失败路径契约（errorCode 权威归属表）` 不加值）。执行入口按固定次序过五道：① 入参 JSON Schema 校验（三路全覆盖、失败不可重试，设计评审 Q3 决议 2026-09-23，检查项与失败语义见 `6.7 Sandbox 检查`）→ ② `sandboxActions(inputJson)` 申报动作（入参形状由 ① 保证；notify 渠道解析失败在申报阶段处理、不构造 action——渠道不存在按确定性失败（`retryable=false`），注册表不可读按瞬态失败（`retryable=true`），解析失败以携带 retryable 标记的运行时异常出口、由 `ToolExecutor` 在 check 前捕获转失败结果；见 `6.1 AgentOSTool 抽象` / ``6.8 通知推送（`NotifyTools`）``）→ ③ `TargetParser.parse` 解析动作的 `target`：`HTTP_REQUEST` / `NOTIFY` 调 `parse(target, null)` 解析为 `ParsedTarget`，其余动作由 `ToolExecutor` 取 `notApplicable()`（`TargetParser` 是统一的 URL 解析器；`ParsedTarget` 标注 `NAMED` / `IP_LITERAL` / `INVALID` 三态，非 URL 动作不经解析、由 `ToolExecutor` 取 `notApplicable()`；URL 解析只此一处，规则见 `6.7 Sandbox 检查`；解析失败即 `INVALID`、在 ④ 之前短路，按确定性失败返回）→ ④ `SandboxCheck.check(action, target)` 白名单（仅内置；经 core 的 `SandboxCheck` 接口触发，tool 的 `SandboxChecker` 实现该接口，第二入参 `target` 即 ③ 产出的 `ParsedTarget`；失败同 ① 口径：不可重试，见 `6.7 Sandbox 检查`）→ ⑤ 执行 Tool。把结果包装成 `ToolResult` 返回给 ReAct 循环，并写入 `tool_invocations` 表；写入次数与失败处置见 `4.3 关键设计点` 的 (5)。（2026-11-11 复核：维持现有指针；审计是旁路，写入失败不改变业务结果。）校验器实施倾向自研基础关键词子集——agentos-core 是纯契约层（新引三方依赖受 agentos/CLAUDE.md 构建章约束），确需引 JSON Schema 校验库则该约束与技术栈清单（`1.2 整体技术栈`）同步修订、不得只改其一；实施前核验 Spring AI 解析 tool call 入参是否已有等价校验（有则双保险；审计落点与不可重试语义无论如何由 AgentOS 侧定义）。Sandbox 校验收口在此层**单一咽喉**：所有内置 Tool 的执行必经 ToolExecutor，校验在执行入口统一调用一次、各 Tool 实现不自行调用——校验逻辑只有一处、测试只测一处、新增工具天然受检（设计评审 Q5①/Q9 决议，2026-09-14）。失败时返回可重试标识，由 Agent（LLM）自行决定是否重试；框架级自动重试放扩展阶段。可重试取值统一口径（设计评审 Q4 裁决，2026-09-24）：瞬态失败（超时、暂时不可达）→ `retryable=true`，确定性失败（文件不存在、权限拒绝、server 业务错）→ `retryable=false`——即 `6.4 Plugin Tool 方式二：自己写 MCP server` 既有 MCP 分类升格为三路统一口径，校验关失败（① schema、④ 白名单）均为确定性、不可重试，同此规则。进 check 前对 ③ 的解析结果做 `ParsedTarget` 断言：`HTTP_REQUEST` / `NOTIFY` 动作解析出的 `target.kind` 必须是 `NAMED` 或 `IP_LITERAL`，违反视为实现缺陷、按确定性失败返回且不进入 check。执行层失败分类同前述统一口径：DNS 解析失败（解析已移至执行层、在连接时完成）归瞬态（`retryable=true`；已发生 303 后一律 `false`）；重定向循环总 deadline 超过（`DEADLINE_EXCEEDED`，与 Tool 档预算同口径）与传输层失败（`TRANSPORT_FAILURE`：DNS 解析失败 / 连接超时 / 暂时不可达）归瞬态（`retryable=true`；已发生 303 后一律 `retryable=false`，按确定性失败处理）；重定向次数超限（`TOO_MANY_REDIRECTS`）、重定向目标协议非法（`SCHEME_NOT_ALLOWED`）、`PRG_AWARE` 策略（Post/Redirect/Get 感知；详细规则见 `6.2 内置 Tool（九个）`）下非 GET 请求收到 301/302（`REDIRECT_METHOD_NOT_PRESERVED`）、集合内 3xx 无可用的 `Location`（`NO_LOCATION`）、集合外 3xx 且当前请求方法为非 GET（`NON_REDIRECT_3XX`，设计裁决 2026-11-05）均归确定性（`retryable=false`）。retryable 语义对模型的呈现：融入失败的 error_message 文本——确定性失败附"（不可重试）"类标注、瞬态失败以超时/暂时不可达等成因文字表达，模型凭文字判断；结构化 `retryable` 字段只落 `tool_invocations` 审计、不单独输出进 prompt。

#### (5) `AgentService` 模块

三种触发源共用的统一入口，也是一次处理的编排者：`process(Session, String)` 做的是——先把当前 Profile 与 user 放进 `ProfileContext`（ThreadLocal，虚拟线程下每个请求天然独立；user 来源：CLI `--user` / Web `X-User-Id` / 钟推和 `runNow`（定时任务手动触发）`schedules.user`，缺省 `default`，与 Session.user_id 同源同值；`POST /api/v1/sessions/{id}/messages` 的 user 以 Session 为准、取 Session.user_id，请求头忽略（可省略，携带非法值亦不报 400）），再调 `ReActLoop.run` 跑完循环，最后在 `finally` 里依次"写终止标记与 `last_active_at`（一次更新）→ 清掉 `ProfileContext`"：消息按轮原子提交入库（提交纪律见 `9.2 SQLite 关系型数据`）——正常完成（含迭代耗尽收尾）时整轮一次提交，总超时、LLM 报错、入库提交失败、Agent 被删除中止四类异常零提交、缓冲丢弃，终止标记与最后活跃时间照写，终止的统一收尾见 `4.3 关键设计点`（同会话并发裁决，2026-09-25；2026-10-05 轮原子提交裁决）。`ProfileContext` 解决的是"工具执行时怎么知道当前是哪个 Agent 与哪个用户"：`AgentOSTool.execute` 的签名不带 Profile，读当前 Agent 与 user 从 `ProfileContext` 取，不改工具接口；列表侧的工具过滤是描述符上的纯投影，在 `PromptBuilder`（`agentos-core`）完成、不在 `execute`；查找的子集由 `ToolRegistry` 的查找实现按当前 Profile 现算——二者是同一条子集规则的两次计算；`NotifyTools` 则按渠道名称查询全局通知渠道注册表。

#### (6) 线程规则（方案 C）

（设计评审 Q1/Q6/Q10/Q11 决议，2026-09-14）

1. 规则一：ReAct 循环**内部**禁止切换执行线程（禁 `@Async`/跨线程 `CompletableFuture`，否则 `ProfileContext` 静默丢失）。
2. 规则二：请求**边界**允许异步（扩展阶段引入），但跨线程传递上下文必须经 `AsyncContextBridge` 三步处理——入口线程取出上下文快照、创建后台任务时随任务携带、后台线程重新绑定为 ThreadLocal 并在任务结束时清理。类本身随扩展阶段首个调用点落地，核心阶段零调用点、不建空壳类。
3. 后台线程创建：AgentOS 自建后台线程统一按"每任务新建一条 Java 21 虚拟线程"创建，不复用线程池（避免 ThreadLocal 残留脏数据）；HTTP 请求线程为虚拟线程，第一天即启用 `spring.threads.virtual.enabled=true`（Spring Boot 3.5.16 官方属性，亦见 `7.1 模块组成`；若实现期实测不可用，允许改用等效机制并回改本节）。
4. 编码风格：边界处绑定一次 ThreadLocal，循环内部与新增组件内部改用显式参数传递。
5. Tool 调用并行（DemandAnalysis.md - `5.4 ReAct 循环（核心能力二：Agent 大脑）` 核心阶段不做；全部异步功能里唯一会破坏规则一的功能）的启用触发条件届时单独决策、单独排期。届时候选技术 ScopedValue 在 JDK 21 为**预览特性**（JEP 446，启用需 `--enable-preview`），其传播模型是结构化并发作用域内随 StructuredTaskScope 子任务自动继承，不是任意跨线程继承。
6. 钉住风险注记：JDK 21 的 synchronized 会钉住虚拟线程载体线程（JDK 24 才修复），SQLite JDBC 驱动内部有本地锁；按 DemandAnalysis.md - `8.1 性能` 的 100 并发 Session 目标加短写事务的规模判断可接受，出现载体饥饿再处理。

### 4.3 关键设计点

#### (1) `MAX_ITERATIONS` 限制

核心阶段默认 10 次，防止 Agent 陷入 Tool 调用死循环，可在 Profile 里覆盖。

#### (2) 消息累积与提交纪律（同会话并发裁决，2026-09-25）

每次迭代都把 LLM 响应和 Tool 结果追加到内存中的消息列表；消息落库采用**轮原子提交**——循环正常完成（含 MAX_ITERATIONS 耗尽收尾）时，轮首 user 消息、全部迭代对（assistant 工具调用消息与该次迭代的全部工具结果）、收尾消息，在循环结束时一次事务写入 `session_messages` 表（`sessions.messages_json` 单列废除，表定义见 `9.2 SQLite 关系型数据`），一轮只产生一个提交事务；提交前进程崩溃、总超时打断、LLM 调用报错、轮末提交失败、Agent 被删除中止五种异常结束时消息缓冲全部丢弃、零提交，已执行迭代不留正文。提交后崩溃见本节 `(5) 终止语义（五类结束的统一收尾，另设第六类触发）`。库中不变式：`session_messages` 只含完整轮——每条已提交 user 消息都带完整回复链，"残留未回复 user 消息"的特例不复存在。审计照留（定义见本节 `(5) 终止语义（五类结束的统一收尾，另设第六类触发）`）：审计与消息解耦，`tool_invocations`/`llm_calls` 逐次即时落库、不随消息缓冲丢弃（2026-10-05 轮原子提交裁决非协商项）；失败追溯优先以审计表为准；缺行时追溯能力下降。（2026-11-11 复核：维持概括句省略“钟推另以 `task_executions` 为补充来源”；该补充见 `4.3 关键设计点` 的 (5) 与 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）`。）所有会话的消息行永久完整保留（存储口径；钟推每次触发创建单轮新会话，不存在无限增长），prompt 注入按 `max-history-turns` 轮边界截取（注入口径，算法见 `9.2 SQLite 关系型数据`）——存储口径与注入口径分离（Session 重构裁决 S8，2026-09-20）。（2026-10-05 轮原子提交裁决）

> **工具结果裁剪（未决）：** 核心阶段 Tool 返回结果不做体积上限、裁剪、淘汰、压缩、截断，完整进入 Session messages 并随每次迭代的 prompt 进入 LLM 请求；大结果场景（如 `read_file` 大文件、HTTP 大响应体）会快速挤占上下文预算。是否增加裁剪（截断、过滤、摘要）已在 DemandAnalysis.md - `12. 风险与未决事项`挂账，核心阶段结束后结合实测决议。

#### (3) 上下文长度管理

核心阶段策略简单：保留 system prompt 和最近 N 轮对话注入 prompt，超出部分不注入——仅注入口径，存储侧消息行（`session_messages`）仍永久完整保留（存储/注入两口径分离见上文 `(2) 消息累积与提交纪律（同会话并发裁决，2026-09-25）`），N 由 Profile 配置默认 20 轮。扩展阶段引入总结压缩。

> **触发源差异化（未决）：** 核心阶段三个触发源（人推：CLI `chat` 与 Web `invoke`；钟推：`AgentScheduler`。invoke 的 channel 为独立常量 `invoke`、每次调用创建单轮新会话，与多轮 chat 会话不混同，见 `9.2 SQLite 关系型数据` / `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）`）共用同一套组装策略，不按触发源差异化。受 LLM 上下文窗口限制，是否按触发源调整组装内容（Bootstrap、长期记忆注入量、对话历史轮数）已在 DemandAnalysis.md - `12. 风险与未决事项`挂账，核心阶段结束后结合实测决议。

#### (4) 核心阶段不做的事项

Tool 调用并行（一次响应里多个 Tool 调用按顺序执行）、Agent 间任务委托、流式响应。这些放扩展阶段。

#### (5) 终止语义（五类结束的统一收尾，另设第六类触发）

ReAct 循环的结束共五种：正常完成（LLM 不再请求 Tool 调用）、达到 MAX_ITERATIONS 耗尽、总超时打断、LLM 调用报错中断（Provider 故障直接报错、无框架级重试，见 `3.1 模块组成`）、**Agent 被删除打断**（在飞轮于步边界查得 Agent 已不在（移出索引或目录已不存在），判据见 `8.2 Profile 配置`）；**提交失败作为第六类触发并入 failed（同会话并发裁决，2026-09-25）**：某轮入库提交失败（busy_timeout 打满、磁盘满等；BUSY 错误面实测样本 2026-10-09，spike/009-sqlite D3：org.sqlite.SQLiteException、消息原文「[SQLITE_BUSY] The database file is locked」、vendorErrorCode=5、写方等待 ≈5198 ms 后超时——即 busy_timeout 5000 ms 到点；供正式实现的报错与有限重试出口设计引用）时按 failed 终止——Web 返回 500 内部错误（503 保留给 Provider 故障，见 `7.4 关键设计点`），CLI 打印错误说明，钟推记 `task_executions.success=false`（+`error_message`）。**轮原子提交下的统一收支（2026-10-05 轮原子提交裁决）：正常完成与 MAX_ITERATIONS 耗尽按正常完成收尾——整轮一次事务提交；总超时、LLM 报错、提交失败、Agent 被删除中止四类异常一律零提交（本轮全部已执行迭代不留正文），已提交的完整轮不丢。**共同收尾：正常完成时消息整轮一次提交；总超时、LLM 报错、提交失败、Agent 被删除中止四类异常零提交、审计照留，失败追溯优先以审计表为准（钟推另以 `task_executions` 为补充来源）；总超时打断与 Agent 被删除打断均只发生在步边界（计时机制见 `7.4 关键设计点`，删除中止判据见 `8.2 Profile 配置`）；finally 无消息提交动作，写终止标记与 `last_active_at`（一次更新）并清理 `ProfileContext`；收尾写入是一条 UPDATE 同写两列；该 UPDATE 失败则两列一起留旧值并记 ERROR 日志，不重试。成功响应与单查均以库值为准；该 UPDATE 失败时成功响应返回旧值（可能为 NULL）。进程崩溃分两个窗口：提交前崩溃，本轮消息零提交，两列留旧值；提交后崩溃，消息已入库、两列留旧值，多轮会话由下一轮收尾覆盖。崩溃落在上述任一窗口时，单轮会话（invoke / 钟推 / generate）没有下一轮可覆盖，`last_termination` 停在 NULL 或旧值，追溯优先以审计表为准。

审计照留的定义：审计写入（仅 `tool_invocations` 与 `llm_calls` 两张审计表）不随轮原子提交回滚，消息零提交时已完成的审计行仍在；写入本身失败时可能缺行，属已接受风险，缺行时追溯能力下降。审计写入每次只尝试一次（单次最长等满一个 `busy_timeout`，当前 5000 ms）；失败即放弃，不重试、不补偿；本轮继续，ReAct 迭代计数照常；`ToolResult` 与 LLM 响应原样返回。只捕获审计写入本身的异常；Tool 失败转 `ToolResult`，LLM 失败走终止语义。`task_executions` 的写入失败不在本条范围。（2026-11-11 裁决：使用标准词；QA 原词仅作历史记录）

差异如下：

- 终止标记：`sessions` 表新增可空列 `last_termination` 记录上次结束方式（`normal` / `exhausted` / `interrupted` / `failed` / `agent_not_exist`，见 `9.2 SQLite 关系型数据`）。核心阶段无归档概念（Session 重构裁决 S5，2026-09-20）：`sessions` 表不设 `status` 列、无归档/清理流程，会话数据永久保留；人推多轮会话异常结束后同 session-id 仍可继续对话。下文「Session 标 `interrupted` / `failed` / `agent_not_exist`」均指写入 `last_termination` 列。
- MAX_ITERATIONS 耗尽不是错误：把"已达最大迭代次数（默认 10）"的说明连同最后一次迭代的可用内容作为最终响应写入 Session 正常返回，触发源拿到的是可用回复，不是空错误（耗尽按正常完成收尾、整轮提交——2026-10-05 轮原子提交裁决）。
- 总超时：Web Service 返回 504，CLI 打印超时说明，钟推记 `task_executions.success=false`（+`error_message`），Session 标 `interrupted`；本轮零提交，已执行迭代不留正文（2026-10-05 轮原子提交裁决）。
- LLM 报错：Web Service 返回 503（`7.4 关键设计点` 的错误码规范"503 Provider 故障"），CLI 打印错误说明，钟推记 `task_executions.success=false`，Session 标 `failed`；本轮零提交、审计照留（2026-10-05 轮原子提交裁决）。
- Agent 被删除：`Web Service` 与 `CLI` 按各自入口报「Agent 不存在或未注册（可能是校验失败未注册，或已被删除）」并带错误码 `AGENT_NOT_EXIST`（API 侧 HTTP 404，见 api.md - `§4 失败路径契约（errorCode 权威归属表）`）；钟推记 `task_executions.success=false`（+`error_message` 说明 Agent 已被删除）；Session 标 `agent_not_exist`；本轮零提交、审计照留（与总超时同款，判据见 `8.2 Profile 配置`）。
- **用户主动中断（挂账）：** 不在上述异常清单内（核心阶段 CLI 为单进程顺序输入、无中断功能），此类结束的消息提交语义未定义——挂账至中断功能立项；届时必须一并裁决该类结束的提交行为（含是否修订「session_messages 只含完整轮」不变式）。

---

## 5. 核心能力三：Memory 三层记忆

Memory 是 AgentOS 区别于普通 chatbot 的核心能力。三层记忆是完整设计，核心阶段做会话和长期两层，情景记忆放扩展。

> **架构调整说明：** Memory 做成三层记忆的统一门面，对 ReAct 循环只暴露一个 `MemoryService` 接口，内部再分会话记忆和长期记忆。这样对外叙述的"三层记忆"和内部实现一致，ReAct 循环不需要分别去问 Session 和 `MEMORY.md` 两个地方（prompt 侧仅长期记忆进 prompt，见 `4.2 模块组成`）。

### 5.1 模块组成

#### (1) `MemoryService` 模块（统一门面）

对 ReAct 循环暴露统一的记忆读写接口。内部把会话记忆委托给 `SessionManager`（底层是 SQLite 的 Session 存储），把长期记忆委托给 `LongTermMemoryStore` 后端（默认 `MarkdownMemoryStore`，底层是 `MEMORY.md` 文件）。ReAct 循环组装 prompt 时，长期记忆经 `MemoryService` 一个入口获取；会话历史不经 `MemoryService`，由 `PromptBuilder` 独立注入（见 `4.2 模块组成` 的五部分）。这是相对原设计的关键调整，避免 Memory 概念横跨两个模块却没有统一入口。（设计评审 Q1 决议，2026-09-18）模块归属注记：本门面实现 core 的 `LongTermMemoryView` 接口（一方法读视图），其委托的 `LongTermMemoryStore` 后端接口归 `agentos-core`——View 是 `MemoryService` 在 core 侧的投影，所有记忆访问仍经本门面，`5.3 Memory 注入到 system prompt` 的门面原则不变（与 `10. 项目工程结构`（memory 行）同口径）。View 仅承载读投影，写路径仍由 `MemoryTools` 经门面走 `LongTermMemoryStore`。

![Memory 架构：MemoryService 门面统一收口 SessionManager 和 LongTermMemoryStore 接口，接口下三档后端按 memory.backend 切换](imgs/docs-memory-service.svg)

#### (2) `LongTermMemoryStore` 后端接口（可插拔）

长期记忆抽成一个后端接口，把"长期记忆的读写契约"和"具体存哪、怎么存"解耦——这是早期方案评审定下的"接口墙"在实现层的落地。模块归属（见 `10. 项目工程结构`）：接口本体归 `agentos-core`——它在 memory 与 storage 两模块均有实现类，只能住中立的家；接口墙语义与下述四条行为契约不变。对外四个方法：

- `append(agent, user, content, scope)`（追加内容到指定分区，`scope` 取 `MemoryScope.CORE` 或 `ARCHIVAL`，默认 `ARCHIVAL`）
- `load(agent, user)`（返回核心记忆区全量 + 归档记忆区截断后的内容）
- `recallByKeyword(agent, user, query)`（按关键词检索，只在归档记忆区做匹配，核心区不参与检索因为它本来就会被全量注入）
- `truncateIfNeeded(agent, user)`（对归档记忆区执行超限截断，`load` 内部调用它；核心记忆区永不截断）。**截断为视图级（见本节 `(4) 并发写保护与写入语义（单实例进程内）` 段，Q2 决议 2026-09-18）：只裁当次注入 prompt 的归档段视图，文件本体不动，被裁条目仍可经 `recall_memory` 检索。** 预算按字符数计，配置键 `agentos.memory.archival-max-chars`（application.yaml 默认 20000，注释指向 TechnicalSolution.md - `5.1 模块组成`；W1 按默认模型组合实测校准；配置值全局唯一、作用于每一档（不按 Agent 配不同值）——无验收场景，与 `7.4 关键设计点` 的超时覆盖裁决（2026-09-17 Q5）同口径）。超限时保留归档区最近内容、裁掉最旧。各后端按同一字符预算实现：Markdown 档直接裁归档段字符串；SQLite/Mem0 档落地时按同预算对齐（`5.5 核心阶段不做的部分` 的"sqlite 用 LIMIT 条数"是其近似口径，届时修正）。（设计评审 Q3 决议，2026-09-18）

身份参数 `(agent, user)` 由 `MemoryService` 内部从 `ProfileContext` 取得后代入；本接口四方法的唯一消费方是 `MemoryService` 门面——`PromptBuilder` 的读路径经 core 的 `LongTermMemoryView` 接口，不直连本接口（见 `5.3 Memory 注入到 system prompt`）。双轨分工：本接口四方法旧路径的内部代入不变；新增的 `LongTermMemoryView` 一方法接口走显式传参（调用方从 `ProfileContext` 读出 `(agent, user)` 后传入）——门面原则不变。整树生命周期删除不经本接口读写契约路径：Markdown 档整树删除由删除流程执行（`MarkdownMemoryStore` 不新增删除方法），行级 / 远端删除随 `SqliteMemoryStore` / `Mem0MemoryStore` 建表 / 联调方案在接口契约中补齐；“唯一消费方”约束维持不变。

所有实现共同遵守四条行为契约：①不缓存（每次重新读文件/查库/调 API）；②核心记忆区永不被截断，截断只作用在归档区；③写核心还是写归档由 Agent 经 `scope` 显式指定，系统不猜；④`recall` 是关键词检索不做复杂化。核心阶段**不做自动抽取**，分区完全由 Agent 通过 `save_memory` 的调用时机和 `scope` 参数手动决定，这是信号驱动升级原则在 Memory 模块的体现——自动从对话历史提炼记忆放到扩展阶段。

#### (3) 后端实现三档

核心阶段交付 Markdown 默认档；`LongTermMemoryStore` 接口预留 `memory.backend` 切换，SQLite/Mem0 档随后补齐。递进对应早期方案评审讲的三级演进：

- **`MarkdownMemoryStore`（默认）。** 底层操作 `.agentos/memory/<agent>/<user>/MEMORY.md`（每 `<Agent, User>` 二元组一份，见 ``5.2 MEMORY.md 文件设计（默认后端 `MarkdownMemoryStore`）``）一个 Markdown 文件，按 `## 核心记忆` / `## 归档记忆` 两个 header 分区（详见 ``5.2 MEMORY.md 文件设计（默认后端 `MarkdownMemoryStore`）``）；截断是字符串裁归档段，检索是 `String.contains` 行匹配。零依赖、人可读、git 可跟踪，记忆量不大时的首选。
- **`SqliteMemoryStore`。** 记忆按条入库到 `memory_entries` 表（随对应 JPA 实体由 `ddl-auto=update` 创建，与 sessions/审计表同口径；结构演进见 `9.2 SQLite 关系型数据`），截断变成归档查询的 `LIMIT N`、检索变成 SQL `LIKE`、核心区用 `WHERE scope='CORE'` 全量取。仍**零外部依赖**（复用已有 SQLite），记忆量上千、要结构化查询时的升级档。模块归属：实现归 `agentos-storage`（随 `MemoryEntryRepository`），`LongTermMemoryStore` 接口归 `agentos-core`（见 `10. 项目工程结构`）。
- **`Mem0MemoryStore`。** 接一个**自托管** Mem0 记忆层（数据不出域），Java 侧走 REST 集成，`append/load/recall` 翻译成 Mem0 的 add/get/search——提炼、冲突消解、语义检索都交给 Mem0。凭证与地址走环境变量占位。这是"真需要智能记忆"时的外部集成档，对应早期评审"记忆若非核心差异化能力、集成可自托管方案是理性选择"的判断。
#### (4) 并发写保护与写入语义（单实例进程内）

写只有一个原语——锁内"读-改-写"整文件（append 在此原语内完成；分区顺序核心区在前，scope=CORE 条目插在文件中部的核心区段内，纯尾部追加覆盖不了这种插入），按档文件绝对路径各持一把进程内 `ReentrantLock`（`Map<路径, 锁>`；同一档内写互斥，不同档互不阻塞，停泊虚拟线程、不钉载体线程）。整文件替换走临时文件加原子移动——临时文件与 MEMORY.md 同目录（同一文件系统 rename 才保证原子），进程写一半被杀不留半个文件，残留临时文件在下次写入前清理。`load`/`recall` 读不持锁、不保证强一致：替换瞬间并发读看到新旧任一完整档，契约①（不缓存、每次重读）保证下一迭代自愈。归档区超限截断定为**视图级**（"视图"＝每次组装 prompt 时在内存里现裁出来的那份归档段内容——只在当次调用里存在，不落盘、也不是数据库视图（SQL VIEW）；MEMORY.md 文件本体一个字不动）：`truncateIfNeeded` 只裁注入 prompt 的归档段视图、不回写文件，文件保留完整历史、被裁条目仍可被 `recall_memory` 检索——该语义与 `SqliteMemoryStore` 的 `LIMIT N`（不删行）、Mem0 档 get/search 一致，被裁条目三档均可检索，且 `5.5 核心阶段不做的部分`"md 裁字符串、sqlite 用 LIMIT"的现有描述本就是视图级，此处是向 `5.5 核心阶段不做的部分` 对齐而非改口径；落盘级截断会使 `load` 成为写路径、读路径被迫持锁（打穿 `14. 性能和可扩展性考虑`的 1000 并发读论证），故与并发写保护一并定案。核心阶段为单实例部署，多实例并发控制随扩展阶段分布式改造处理。并发写保护配套防回归测试：同一档的 N 条虚拟线程 × M 次 append 栅栏对齐后同时起跑，断言 N×M 条全部在档、且"## 核心记忆 / ## 归档记忆"两个分区 header 完整；落位见各阶段实施计划。（设计评审 Q2 决议，2026-09-18）


换后端只改 `memory.backend` 一行配置，`MemoryService` 以上（`PromptBuilder`/`MemoryTools`/`ReActLoop`）一个字不动——这就是接口墙的价值兑现。`recallByKeyword` 也预留了语义升级空间（Mem0 档已是语义检索），切换底层不影响上层。

#### (5) `MemoryTools` 子模块

把长期记忆暴露给 Agent 调用，包含 `save_memory` 和 `recall_memory` 两个内置 Tool，实现 core 的 `AgentOSTool` 五方法接口（schema 手写，与其他内置 Tool 同一套声明方式，见 `6.1 AgentOSTool 抽象`），由 Spring 容器按契约在运行时收集、`ToolRegistry`（tool 模块）注册，跟其他内置 Tool 一视同仁——运行时装配不构成 memory→tool 模块依赖；sandboxActions 申报空清单——记忆读写无涉外动作可申报（见 `6.7 Sandbox 检查`，设计评审 Q5 裁决 2026-09-24）。

#### (6) 会话记忆

由 `SessionManager` 实现。统一规则：所有入口（CLI 启动、`POST /api/v1/sessions`、钟推与 `runNow` 每次触发、invoke 每次调用、generate）创建/读取会话一律经本门面，`SessionStore` 只由本门面使用；session_id 由本门面生成：四元组 `<channel>-<user>-<profile>-<uuid>`，uuid v4。`SessionManager` 是进程内会话存取的门面，归 `agentos-core` 模块，SQLite 存取经 core 的 `SessionStore` 接口（实现在 storage，轮原子提交语义不变）：按 session_id 读取 Session、创建 Session（`session_id` 由本门面生成；创建由各触发途径显式发起——CLI 启动 / `POST /api/v1/sessions` / 钟推与 `runNow` 每次触发 / invoke 每次调用 / generate（扩展阶段），见 `8.4 Channel 接入` / `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` / `8.5 定时任务（第三种触发源）`；无隐式 getOrCreate，按 id 查无此 id 即报错）、追加消息、按 `max-history-turns` 轮边界截取读取、会话列表（按 `last_active_at` 倒序取前 N）与 messages 首条预览读取、消息按轮原子提交入库（提交纪律见 `9.2 SQLite 关系型数据`）、循环终止时写终止标记与最后活跃时间（由 `AgentService` 在 finally 调用，终止语义见 `4.3 关键设计点`）；session_id 对调用方不透明，channel/user/profile 三元组以独立列存于 Session 行（见 `9.2 SQLite 关系型数据`）。第一周内存版，第三周起落 SQLite（表结构与建表口径见 `9.2 SQLite 关系型数据`，模块清单见 `10. 项目工程结构`）。`MemoryService` 把它作为三层之一统一对外。（设计评审 Q4 决议，2026-09-18）

#### (7) 长期记忆隔离模型（按 `<Agent, User>` 二元组分档，设计评审 Q5 决议 2026-09-20）

每个二元组一份独立的 MEMORY.md：按 `<Agent, User>` 隔离，路径布局 `<agent>/<user>/`（按 Agent 聚合——**记忆档按 Agent 名分档，与 Agent 同生命周期**：删除 Agent 时由删除流程将 `memory/<agent>/` 整棵树一并移除（不经本接口读写契约路径），重建同名即全新，不继承；不同持有者先后使用同名互不干扰（旧档已随删）。`SqliteMemoryStore` / `Mem0MemoryStore` 档随其建表 / 联调方案与本节同语义对齐（记忆随删、重建即全新），行级 / 远端删除动作随其方案定。操作确认 / 权限 / 快照三件套（含记忆恢复）是已知缺口，扩展阶段统一补；三件套挂账见 DemandAnalysis.md - `12.2 未决事项`。正常删除后记忆档已不存在，无孤儿可读，重建即全新（若因删除半途失败或删除窗口内并发 `save_memory` 写入留下孤儿记忆档，由新建时的三态检查拦截拒建并支持重发删除清理）。删除语义见 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器`` 与 `8.7 命令行工具`）；user 来源与缺省 `default` 见 `4.2 模块组成`（CLI `--user` / Web `X-User-Id` / 钟推和 `runNow`（定时任务手动触发）`schedules.user`；发消息端点以 Session 为准）；user 格式约束 `[a-z0-9-_]{1,32}`、非法值入口显式拒绝报错不做静默转换（见 `9.2 SQLite 关系型数据`）；跨 Agent / 跨用户共享信息不通过 Memory 承载（共享需要受控的发布/审核机制，受控机制核心阶段不做），将来单独立项设计；三档后端对齐——`memory_entries` 扩展阶段建表时以 `agent_id`/`user_id` 两列（或分表）承载同一隔离键（见 `9.2 SQLite 关系型数据`）。

### 5.2 MEMORY.md 文件设计（默认后端 `MarkdownMemoryStore`）

默认后端的档位置 `.agentos/memory/<agent>/<user>/MEMORY.md`（首次 `save_memory` 时自动创建目录与文件；init 不预建，见 `8.1 工作区初始化`），内部用两个一级分区组织，每条记忆带日期 header：

![MEMORY.md 内部结构：核心记忆区永远保留，截断和检索只作用在归档记忆区](imgs/docs-memory-structure.svg)

格式不做更严格的规定，Agent 写什么 LLM 自己理解就行，简单但有效；两个分区只是组织方式上的区分。换到 `SqliteMemoryStore` 时同一套"核心/归档"语义落到 `memory_entries` 表的 `scope` 列，换到 `Mem0MemoryStore` 时落到 Mem0 的 metadata——分区约定不变，存储形态随后端而变。

### 5.3 Memory 注入到 system prompt

ReAct 循环每次组装 prompt 时，`PromptBuilder` 经 core 的 `LongTermMemoryView` 接口（显式传入从 `ProfileContext` 读出的当前 `<Agent, User>`；该接口由 memory 模块的 `MemoryService` 实现，其内部经 `LongTermMemoryStore.load()` 取数）取得长期记忆；会话历史由 `PromptBuilder` 独立注入；轮边界截取由会话侧 `SessionManager` 完成（内部调 `SessionStore.loadRecentRounds`；2026-11-10 裁决归属改定）。长期记忆每次重新读不做缓存（契约一），这样 Agent 调用 `save_memory` 后下一迭代立刻能看到——Markdown 档每次读一个小文件、SQLite 档每次查库、Mem0 档每次调 API，性能都可接受。扩展阶段可在门面背后加 in-memory cache 加失效机制。

### 5.4 MEMORY.md 跟 USER.md 的区别

| 文件 | 来源 | 读写方 | 用途 |
|------|------|--------|------|
| `USER.md` | 用户手写 | AgentOS 只读不写 | 用户的"初始设定"（Bootstrap 文件） |
| `MEMORY.md` | Agent 通过 `save_memory` 写入 | AgentOS 读写 | Agent 的"成长记录"（长期记忆） |

两者都进 system prompt，但来源和生命周期不同。

### 5.5 核心阶段不做的部分

- 自动抽取（由 LLM 自己决定何时调 `save_memory`，Markdown/SQLite 两档不自动从对话提取；Mem0 档的自动抽取是其自带能力，用不用取决于是否切到该后端）
- 内置向量库（核心阶段 md/sqlite 两档不引入向量依赖；需要语义检索时切到 `Mem0MemoryStore` 由外部服务承担，不在 AgentOS 进程内自建向量层）
- 情景记忆（放扩展）
- Memory Wiki（结构化 claim/evidence、矛盾检测）
- 记忆压缩（超长简单截断，md 裁字符串、sqlite 用 LIMIT）
- 知识图谱后端（门槛比向量更高，真需要时集成 Graphiti 类可自托管方案，不自造）

---

## 6. 核心能力四：Tool 体系

Tool 是 Agent 可以调用的外部能力。AgentOS 的 Tool 分两类：**内置 Tool** 由 AgentOS 提供，**Plugin Tool** 由业务方扩展。Plugin Tool 有三种接入方式，按门槛从低到高排。

> **模块调整说明：** 核心阶段 Tool 相关合并为一个 `agentos-tool` 模块（内置 Tool、MCP Client、`ToolRegistry`、Sandbox 都在里面），不拆成 builtin/skill/mcp 三个模块。原因是它们共享同一个 `AgentOSTool` 抽象和 `ToolRegistry`，耦合度高，核心阶段没必要拆细。
>
> 另外，一个 Agent 目录（`AGENT.md` 及其 `skills/` 绑定视图）不是 Tool，而是上下文来源：正文和已绑定 Skill 元数据进入 system prompt，Skill 正文经 `read_file` 按需读取。因此 `AgentLoader`/`ContextLoader` 归上下文层，不放进 Tool 体系。

### 6.1 AgentOSTool 抽象

AgentOS 内部统一的 Tool 抽象接口。内置 Tool、`@Tool` 注解的 Plugin Tool、MCP Tool 都被包装成 **`AgentOSTool`** 实例注册到 `ToolRegistry`，ReAct 循环不感知具体 Tool 的来源。工具必须能从入参 JSON 重算执行阶段需要的一切；Agent 与 user 仍从 `ProfileContext` 取得，不在重算范围内。`ToolExecutor` 在执行一次 `tool_call` 期间不触发 `save_memory`——记忆写入只能是模型自己发起的一次工具调用，不是别的工具执行过程中的副产物。

`AgentOSTool` 接口约定五个核心方法（设计评审 Q9 决议，2026-09-14）：

- `getName`
- `getDescription`
- `getInputSchema`（JSON Schema；亦为 ToolExecutor 执行入口入参 schema 校验的依据——三路全覆盖、无豁免，设计评审 Q3 决议 2026-09-23）
- `execute`（接收 JSON 输入返回 `ToolResult`）
- `sandboxActions(inputJson)`（返回本次调用待校验的 SandboxAction 清单，供 ToolExecutor 在执行入口统一校验；申报阶段无法构造动作时可抛出携带 retryable 标记的运行时异常，由 ToolExecutor 在 check 前捕获并转失败结果，异常类名与契约归属由渠道解析设计定稿承接；见 `6.7 Sandbox 检查`。无默认实现——新增内置 Tool 不实现就编译不过，受检是编译期保证；MCP Tool 与 @Tool Bean 的适配实现返回空清单 = 豁免，对齐 `6.7 Sandbox 检查` 的覆盖边界；内置 MemoryTools 亦返回空清单，但语义是"无涉外动作可申报"、非豁免（设计评审 Q5 裁决，2026-09-24））

`ToolResult` 包含成功标识、结果内容、错误信息、是否可重试（取值口径与对模型的呈现方式见 `4.2 模块组成`：语义融入 error_message 文本、结构化字段仅落审计），另有可选 `metadata`（审计元数据，不进入模型上下文，只落审计）：`redirectChain`（重定向链）、`postRedirectedToResult`（仅在非 GET 请求后跟 303 时为 true）与 `finalStatus`（最终响应状态码，只在重定向循环正常结束时写入，最终响应为 4xx / 5xx 也照写）为其中三项。三键均为可选键：条件不满足时不出现（不得写 `false` / `null` 占位）；`metadata` 永不为 null（缺省空映射）；`redirectChain` 仅在非空时写入该键，链项一律转为 `Map<String, Object>`（键 `url` / `status` / `method`）以保证 JSON 可序列化；完整 `ToolResult`（含 `metadata`）序列化写入 `tool_invocations.result_json`。`metadata` 的序列化在 `agentos-storage` 的审计实现（Jackson）完成，`agentos-core` 不引 JSON 库。

![Tool 调用流程：LLM 决定调用 → AgentOS 执行 → 外部世界 → 结果回填](imgs/docs-tool-flow.svg)

### 6.2 内置 Tool（九个）

核心阶段提供九个内置 Tool，分五组：

- **`FileTools`**：`read_file`、`write_file`、`list_dir`，路径动作经 `sandboxActions` 申报、由 ToolExecutor 统一校验（见 `6.7 Sandbox 检查`）
- **`ShellTools`**：`shell` Tool 直接执行白名单内的可执行文件与参数数组，带超时；不经 Shell 解释；白名单项为可执行文件的绝对路径（`toRealPath()` 解析后精确匹配，不支持通配）
- **`HttpTools`**：`http_get`、`http_post`；GET 豁免域名白名单，`http_post` 在 `target.kind == NAMED` 时命中域名白名单；不做 IP 与请求头检查；`headers` 为可选入参，不再过滤
- **`MemoryTools`**：`save_memory`、`recall_memory`（归 Memory 模块，但作为内置 Tool 注册；sandboxActions 申报空清单——五组中唯一的空申报特例，其余四组默认申报对应动作，见 `6.7 Sandbox 检查`）
- **`NotifyTools`**：`notify`（把消息推送到全局注册表中按名引用的通知渠道，详见 ``6.8 通知推送（`NotifyTools`）``）

这九个覆盖"让 Agent 能读写文件、跑命令、调外部 API、记事、往外推通知"的最短链路。

**内置 Tool 入参表（九个）：** 各 Tool 的最小入参 schema 如下；完整校验规则见 `6.7 Sandbox 检查`。

| Tool | 入参 schema（最小） | 说明 |
|---|---|---|
| `read_file` | `{ path: string（必填） }` | 路径受 `agentos.sandbox.file.allowed-paths` 校验；当前 Agent 自己的目录按「当前 Agent 目录隐式放行」放行（见 `6.7 Sandbox 检查`） |
| `write_file` | `{ path: string（必填）, content: string（必填） }` | 路径受 `agentos.sandbox.file.allowed-paths` 校验（隐式放行只覆盖读，写不豁免）；目标不存在时按 `6.7 Sandbox 检查` 的文件路径白名单匹配期第 2 支处理 |
| `list_dir` | `{ path: string（必填） }` | 路径受 `agentos.sandbox.file.allowed-paths` 校验；当前 Agent 自己的目录按「当前 Agent 目录隐式放行」放行（见 `6.7 Sandbox 检查`） |
| `shell` | `{ executable: string（必填，绝对路径）, args: string[]（可选） }` | 可执行文件受 `agentos.sandbox.shell.allowed-commands` 校验 |
| `http_get` | `{ url: string（必填，完整 http/https URL，含 query）, headers?: object（可选） }` | GET 豁免域名白名单；不做 IP 与请求头检查 |
| `http_post` | `{ url: string（必填）, body: string（必填）, contentType?: string, headers?: object（可选） }` | `target.kind == NAMED` 时命中域名白名单；不做 IP 与请求头检查 |
| `save_memory` | `{ content: string（必填）, scope?: string（CORE / ARCHIVAL，缺省 ARCHIVAL） }` | 写入当前 `<Agent, 用户>` 档 |
| `recall_memory` | `{ query: string（必填） }` | 只在归档区做关键词匹配 |
| `notify` | `{ content: string（必填）, channel: string（必填） }` | `channel` 为通知渠道注册名 |

两条通用约束：①未知字段拒绝——按 `6.7 Sandbox 检查` 的入参 schema 校验规则执行；②schema 手写 JSON text block，改 `execute` 参数必须同步改 schema。

HTTP Tool 行为约束：①协议只允许 `http` 与 `https`，其他协议直接失败；②重定向由执行层显式循环跟随，最多 `agentos.sandbox.http.max-redirect` 跳，只跟随 `http` / `https`（执行器关闭所用 HTTP 客户端的自动重定向、逐跳手写循环）。重定向逐跳按固定次序处理，先后次序为五步：① 策略判定（可否跟随）→ ② `Location` 可用性（`NO_LOCATION`）→ ③ 调 `parse(location, currentUrl)` → ④ `kind == INVALID` 的逐跳失败映射（`SCHEME_NOT_ALLOWED` / `NO_LOCATION`）→ ⑤ `max-redirect` 上限判定（`TOO_MANY_REDIRECTS`）。判定不跟随的失败跳（如 `PRG_AWARE` 下非 GET 收到 301/302）在 `Location` 非空时也调一次 `parse(location, currentUrl)`，只取 `redacted`（`kind` 为 `NAMED` / `IP_LITERAL`）或 `null`（`kind == INVALID`，含 `Location` 不可解析）同时供 `failureLocation` 与该跳 `RedirectHop.url` 消费，不跟随；实参形态仍是 `parse(location, currentUrl)`，不新增第四种调用形态。每收到一次重定向集合 `{301, 302, 303, 307, 308}` 内的 3xx 响应，均按 `RedirectHop.url` 的条件式语义向 `redirectChain` 追加一条当前 `RedirectHop`——无论在第 ①、②、④、⑤ 步终止还是继续跟随；步骤 ⑤ 触发 `TOO_MANY_REDIRECTS` 时因已通过 ①–④，其 `url` 恒取已解析的下一跳 `redacted`。非 GET 请求收到 303 且被 `max-redirect` 上限阻断时 `postRedirectedToResult = false`；`postRedirectedToResult = true` 仅限非 GET 请求、且仅当 303 被跟随且结果页 GET 实际发出，其余情形（含纯 GET 收到 303、非 GET 303 被 `max-redirect` 上限阻断、非 GET 303 因 `NO_LOCATION` / `SCHEME_NOT_ALLOWED` 终止）一律 `false`；上述非 GET 收到 303 的终止情形，错误信息仍带提示：`http_post` 侧写「POST 可能已处理，不要直接重试」（notify 侧为「消息可能已处理，不要直接重试」）。`max-redirect = 0` 收到集合内 3xx 时，仅当步骤 ①–④ 全通过（策略允许跟随且 `Location` 非空、可解析、协议合法）才在步骤 ⑤ 落 `TOO_MANY_REDIRECTS`；否则按五步序分别落 `REDIRECT_METHOD_NOT_PRESERVED`（步骤 ①）、`NO_LOCATION`（步骤 ② 或 ④）、`SCHEME_NOT_ALLOWED`（步骤 ④）。`http_get` 跟随重定向集合内全部 3xx（301/302/303/307/308）。`http_post` 与 notify 采用 `PRG_AWARE` 策略（Post/Redirect/Get 感知：仅当当前请求方法为非 GET；303 之后跟出的结果页 GET 与 `http_get` 首跳同按 GET 规则跟随集合内全部 3xx）——307/308 保留方法与正文，303 跟 GET 并返回结果页、标 `metadata.postRedirectedToResult=true`，301/302 不跟随、确定性失败，错误信息含状态码与「POST 可能已处理，不要直接重试」；`failureLocation` 非空时另含 `Location`（脱敏），为空时统一写固定短语「无可用的 `Location`」（成因区分只进 DEBUG 日志；notify 侧为「消息可能已处理，不要直接重试」）；集合内 3xx 无可用的 `Location`（缺失、空串，或 `Location` 解析为 `URL_UNPARSEABLE` / `HOST_EMPTY`）按确定性失败；此类失败 `failureLocation == null` 时错误信息统一写固定短语「无可用的 `Location`」，成因区分只进 DEBUG 日志；仅当策略允许跟随且 `outcome == SCHEME_NOT_ALLOWED` 时，错误信息按 `outcome` 写成因文字、不写该固定短语（此时 `failureLocation` 同为 `null`）；303 的结果页 GET 失败时 `success=false`，错误信息写「POST 可能已处理；结果页获取失败；不要直接重试」（notify 侧同式）。最终响应为 4xx / 5xx 时 `success=false`、`retryable=false`（循环正常结束不等于 HTTP 2xx）；重定向次数超限（`TOO_MANY_REDIRECTS`）按确定性失败返回（超限失败时 `redirectChain` 保留已记录的全部跳，含触发超限的这一跳）。重定向循环共享当前调用生效的 Tool 档预算（`agentos.timeout.tool`，含 Profile `settings.timeout.tool` 覆盖），循环总 deadline 超过（`DEADLINE_EXCEEDED`）与传输层失败（`TRANSPORT_FAILURE`，执行器捕获 DNS / 连接超时）均保留已发生的跳与 303 标记，按瞬态失败（`retryable=true`）返回；已发生 303 后任何失败一律 `retryable=false`（错误信息「可能已处理；结果页获取失败；不要直接重试」）；重定向集合为 `{301, 302, 303, 307, 308}`，集合外 `300` / `304` / `305` / `306` 按「收到该 3xx 的请求方法」分流（设计裁决 2026-11-05：请求方法为 GET 时按最终响应返回、`success=true`、状态码进 `metadata.finalStatus`；请求方法为非 GET 时确定性失败、`retryable=false`、错误信息「服务端未处理提交（状态码 N），不要直接重试」）。相对 `Location` 按当前跳的 URL 解析。逐跳解析失败在 `RedirectOutcome` 侧只映射到两个值：`SCHEME_NOT_ALLOWED` 同名；`URL_UNPARSEABLE` / `HOST_EMPTY` 落 `NO_LOCATION`。重定向目标不检查 userinfo（设计裁决 2026-11-04）——`Location` 原样作为下一跳，不拒绝、不改写、不剥离，只有首跳 URL 受 userinfo 拒绝规则约束。「不改写」指不剥离 userinfo、不改写查询串；把相对引用按当前跳的 URL 拼成绝对地址属解析，不算改写。`Location` 的原值（含 userinfo 与查询串）由 `raw` 承载并发请求；片段按 `6.7 Sandbox 检查` 的 ``(1) `SandboxCheck` 接口`` 的第 0 步规则 2 的读法处理，`redacted` 只用于审计链。域名白名单只校验首跳 URL，后续跳不校验，审计记录重定向链供追溯。后续跳请求头规则：业务请求头只作用于首跳，307/308 的重发保留正文相关头（`Content-Type` / `Content-Length`），303 之后的 GET 丢弃正文且不携带正文相关头与原请求的条件请求头，其余后续跳只带运行必需头（如 `User-Agent`）。请求头已无黑名单过滤，模型可发条件请求头（如 `If-None-Match`）触发 304，按前文「收到该 3xx 的请求方法」分流规则处理。最终响应体进 `ToolResult.content`，最终 URL 不进入模型侧内容；审计侧不设单独的最终 URL 字段——重定向循环正常结束（`outcome == SUCCESS`）且 `redirectChain` 非空（发生过集合内重定向）时，最终 URL 以 `redirectChain` 末项的脱敏 `url` 落审计；`outcome != SUCCESS` 的调用一律不套用该句（含未跟随 3xx 即失败的 `SCHEME_NOT_ALLOWED` / `NON_REDIRECT_3XX` / `REDIRECT_METHOD_NOT_PRESERVED` / `NO_LOCATION`）：`finalStatus` 为 0、`finalBody` 无意义，`redirectChain` 即使非空（超限保留触发超限、未被请求的这一跳、`DEADLINE_EXCEEDED` / `TRANSPORT_FAILURE` 保留已发生的跳、303 后失败保留 303 与后续跳）也不记最终 URL；无集合内重定向的调用（无论成功失败）`redirectChain` 键省略，不另记——`HTTP_REQUEST` 的请求 URL 另见 `input_json`（脱敏口径见 `6.7 Sandbox 检查` 的审计入参脱敏段），NOTIFY 的 `input_json` 不含 URL；`redirectChain` 只记集合内 3xx 的跳，集合外 3xx 不进链；`RedirectHop.url` 在该跳 `Location` 解析有效（`kind` 为 `NAMED` / `IP_LITERAL`，即非空、可解析且协议合法）时，记下一跳地址的脱敏形态；`Location` 缺失、空串或 `parse` 返回 `INVALID`（解析失败或协议非法，含 `URL_UNPARSEABLE` / `HOST_EMPTY` / `SCHEME_NOT_ALLOWED`）时，记收到该 3xx 的那次请求的地址的脱敏形态。`status` 为收到该 3xx 的那次请求的响应状态码，`method` 为收到该 3xx 的那次请求的方法。条目数仍等于集合内 3xx 的次数，与『只记集合内 3xx 的跳』不冲突。③不再对请求头做策略校验（含凭证类头 `Authorization` / `Cookie` 可用，设计评审 P21 决议 2026-11-02）；请求头结构检查（头名 token 字符集、头值禁 CR/LF/NUL）不做应用层校验，由所用 HTTP 客户端在实施期验证，客户端不拒绝时补最小检查；请求头数量与总体积不设上限，属已接受的风险；④超时取 `agentos.timeout.tool`（缺省 30s）；⑤请求 URL 的脱敏与审计口径见 `6.7 Sandbox 检查` 的审计入参脱敏段。

**执行层类型定义（`HttpRedirectExecutor`）。** 执行器返回 `RedirectResult`，它是「重定向发生了什么」的唯一事实来源；`HttpTools` 与 `WebhookNotifyAdapter` 都只消费它、不自行推断：

```text
RedirectResult = {
  outcome:                RedirectOutcome,        // 见下
  finalStatus:            int,                    // outcome == SUCCESS 时非 0
  finalBody:              String,                 // outcome == SUCCESS 时的响应体原文
  redirectChain:          List<RedirectHop>,      // 逐跳，见下
  postRedirectedToResult: boolean,                // 仅在「非 GET 请求后跟 303」时为 true
  failureStatus:          int,                    // 失败跳的状态码；无则 0
  failureLocation:        String                  // 失败跳的 Location，已脱敏；无则 null
}
RedirectHop      = { url: String（脱敏 scheme://host/path）, status: int, method: String }
// 主机在此指授权串中的主机部分，含端口
RedirectOutcome  = SUCCESS | TOO_MANY_REDIRECTS | SCHEME_NOT_ALLOWED | NO_LOCATION
                 | REDIRECT_METHOD_NOT_PRESERVED | DEADLINE_EXCEEDED | TRANSPORT_FAILURE
                 | NON_REDIRECT_3XX
```

`RedirectPolicy` 取两值：`FOLLOW_ALL`（`http_get`）与 `PRG_AWARE`（`http_post` 与 notify）。`outcome` 到 `retryable` 的映射：`DEADLINE_EXCEEDED` 与 `TRANSPORT_FAILURE` 为 `true`（仅未发生 303 时）；其余失败为 `false`；已发生 303（`postRedirectedToResult=true`）后一律 `false`。`outcome == SUCCESS` 只表示重定向循环结束，不等于 HTTP 2xx；最终响应为 4xx / 5xx 时 `HttpTools` 仍按 server 业务错口径置 `success=false`、`retryable=false`。

### 6.3 Plugin Tool 方式一：零代码 AGENT.md 目录 加复用 MCP

![Plugin Tool 三档：零代码 AGENT.md 目录+MCP、轻代码自写 MCP server、重代码 @Tool Java Bean，门槛从低到高](imgs/docs-plugin-tool-tiers.svg)

AgentOS **主推**的接入方式。业务方不写代码，只写一个 Agent 目录描述要做的事，LLM 自己理解任务、自己组合调用 MCP 工具。

定义一个 Agent = 写一个目录 `.agentos/agents/<name>/`：`AGENT.md` = frontmatter（运行配置）加任务说明正文，外加可选的 `skills/` 公共 Skill 软连接、`scripts/*.py`、`REFERENCE.md`。一个目录就是一个自足的 Agent。

加载走三层渐进式披露：`AGENT.md` 正文常驻；当前 Agent 绑定 Skill 的 name/description/本地路径每迭代注入；Skill 正文、参考与脚本经底座 `read_file`/`shell` 按需读取或运行。AgentOS 不解析任务步骤、不做工作流引擎。

> 注意 `AGENT.md` 的解析由 `AgentLoader` / `ContextLoader`（`8.3 上下文加载（Bootstrap + AGENT.md 正文）`）负责，不在 Tool 模块里——它是 prompt 的输入源、不是可执行 Tool（见 AiProgrammingGuide.md - `4.6 实施过程中的协作模式` 纠偏表（Agent 目录不是 Tool，加载归 ContextLoader）与 `11.1 术语：一个目录 = 一个 Agent`）。

### 6.4 Plugin Tool 方式二：自己写 MCP server

业务方用任何语言写 MCP server，通过 MCP 协议暴露工具，AgentOS 作为 MCP Client 连接进来。MCP server 配置在 `.agentos/mcp-servers.yaml`，外层为 `servers:` 列表，每条声明 `name`、`transport`、`command`、`args`、`env` 五字段（外层结构与原四字段 `name`、`transport`、`command`、`env` 的基础结构已由 `spike/008-mcp` 实测验证——正式版将 `command` 收窄为不含空白的单可执行文件，不再沿用 spike 按空白拆分，见 spike/008-mcp/README.md - `二、决议（D1-D9）` 的「`D8`」行；`args` 对齐 SDK `ServerParameters` 的入参形状，随正式实现验证）。字段规则见本节「`mcp-servers.yaml` 字段规则」段。

**`mcp-servers.yaml` 字段规则。** 文件顶层只认 `servers:` 一个键；出现其他键时整份文件不合格，全部 server 跳过、记 ERROR 日志、不阻断启动。文件三态：文件不存在、空文档、只有注释、缺 `servers:` 键，或 `servers:` 的值是空列表、空值时，按零 server 处理，正常启动、不记 ERROR 日志；YAML 解析失败（解析器关闭同映射重复键 `allowDuplicateKeys=false`，同映射内重复键按解析失败处置）、解析结果的根节点不是映射（空文档与只有注释除外），或 `servers:` 的值不是列表时，整份文件不合格——全部 server 跳过、记 ERROR 日志（写文件路径与原因，不含条目的值）、不阻断启动。零 server 态与文件级不合格（含顶层多键）下，frontmatter `mcp-servers` 引用的 server 名一律视为不存在。

每条 server 声明五个字段：`name`（必填，非空字符串，规则见下文）、`transport`（必填，核心阶段只认小写 `stdio`，其他取值归扩展阶段）、`command`（必填，非空字符串，不含空白字符 `Character.isWhitespace` 与空字符 U+0000，使用时不裁剪）、`args`（可选，写了就必须是字符串数组且每项不含空字符 U+0000；不写、空值、空列表按空数组处理；逐项直传子进程 argv，不经 shell 解释、不按空白拆、不做通配符展开，项内空格保留）、`env`（可选自由映射，键名不受字段清单约束；写了空值按未声明处理；写了就必须是映射，且每个键都是非空字符串、不含 `=` 与空字符 U+0000，每个值都是字符串且不含空字符 U+0000，不另加 POSIX 字符集正则）。占位符解析：`args` 的每一项与 `env` 的每一个值，仅在「整项占位符」（首尾空白之外恰好是 `${` 加一段非空且不含 `}` 的字符序列再加 `}`）时由 `McpClientService`（`agentos-tool`）在读取 `mcp-servers.yaml` 时用 JDK 读 AgentOS 进程环境变量完成一次解析（花括号内的整段字符序列就是变量名；取环境变量值本身，解析后亦须不含空字符 U+0000），不调用 `agentos-cli` 的 `ConfigLoader`（遵守 `10. 项目工程结构` 规则 6）；`${T:-x}` 这类写法不做默认值展开，按变量名 `T:-x` 查环境变量，查不到归第 ④ 类；嵌在文字中间的占位符（如 `--token=${T}`）与非敏感值原样传递。

八类 server 级不合格统一处置——该 server 跳过、记 ERROR 日志、不阻断启动、不拉起子进程，其余 server 照常：① `command` 违反规则（含空白或空字符 U+0000）；② `args` 不是字符串数组、含非字符串项或项含空字符 U+0000；③ `transport` 不是 `stdio`；④ 整项占位符对应的环境变量缺失或为空串；⑤ 条目含五个字段之外的键（只报键名不报值）；⑥ `env` 不是映射，或有非字符串键（含 YAML 1.1 解析出的布尔、数字、null 键）、空串键、含 `=` 或空字符 U+0000 的键、非字符串值，或值（含占位符解析后）含空字符 U+0000；⑦ 条目不是映射；⑧ `name` 缺失、空值、不是字符串或不合规。日志红线：跳过日志写 server 名与原因，`env` 的值与 `args` 的项严禁进日志，连接失败日志亦不得直接输出底层子进程或环境变量异常的原始消息；条目不是映射或无字符串 `name` 时日志写它在 `servers` 里的序号；`name` 为非法字符串时写该 `name` 与原因；第 ⑥ 类键不合法时日志写出问题的键、不写 `env` 的值——键不是字符串的按解析后类型与文本记录并附提示「环境变量名请写成带引号的字符串」，键是空串或含 `=`、空字符的直接写明原因、不附加引号的提示。

条目的 `name` 必填，须是非空字符串，并符合本节 ``(2) `McpToolAdapter` 子模块`` 注册期校验 ① 的 server 名规则；缺失、空值、不是字符串或不合规的条目按第 ⑧ 类跳过且不进快照。同名条目首条占名（先于第 ① 到 ⑥ 类校验）：列表中首个 `name` 合法的条目占用该名，其后同 `name` 的条目无论首条是否因别的不合格被跳过，都按重名跳过、不拉起子进程（日志写后条 `name` 并注明与第几条重名），且该名已由首条占下、算存在。`McpClientService` 启动期读取 `mcp-servers.yaml` 时做完全部校验，把通过校验的条目固化为不可变 `McpServerConfig` 集合（`McpServerConfig.toString()` 显式省略/脱敏 `env` 值与 `args` 项，防止任何日志意外带出凭证），并把「文件合格且 `name` 合法」的 server 名固化成只读快照，经 `agentos-core` 的 `McpServerCatalog` 接口（恰一个方法 `exists(String serverName)`）供 `AgentLoader` 的 server 名存在性校验取数（见 `8.2 Profile 配置` 的 (1)）；快照先于启动扫描固化、进程生命周期内不变，三条注册路径统一查快照、不重读文件，全工程只此一份解析。零 server 态与文件级不合格下快照为空；因第 ① 到 ⑦ 类不合格被跳过，或启动期连接失败、握手超时、`tools/list` 失败但 `name` 合法的 server 仍在快照内（`McpServerCatalog.exists` 返回 `true`），引用它的 Agent 照常注册（工具子集不含该 server 的工具）。

#### (1) `McpClientService` 子模块

MCP server 的连接维护和工具注册。AgentOS 启动时连接所有配置的 MCP server，调 `tools/list` 拿工具列表，把每个 MCP 工具包装成 `AgentOSTool` 注册到 `ToolRegistry`。失联、超时、错误恢复的核心阶段最小行为（`spike/008-mcp/README.md` 的 D7 决议）：单个 server 连接失败记日志跳过、不阻断其余 server 与启动；SDK 无自动重连，调用失败返回可重试标识、由 LLM 决定是否重试；超时用 SDK 的 `requestTimeout` 与 `initializationTimeout` 双档，各取一个仅全局的键（配置化不硬编码）：`requestTimeout` 取 `agentos.timeout.tool` 的全局值，`initializationTimeout` 取 `agentos.timeout.mcp.initialization-timeout`；两档都不接受 Profile 覆盖，握手等待取两键较小者（规则见 `7.4 关键设计点`）。子进程环境变量用最小集（仅 `mcp-servers.yaml` 声明的 `env` 加 PATH 等运行必需项），不继承 AgentOS 进程全量环境变量——SDK 默认全量继承（追加非替换），进程密钥可能经 server 回显进入工具结果与审计表（`spike/008-mcp/README.md` 的 D8 决议安全发现）。`tools/list` 超时或失败按连接失败同款处置：跳过该 server、记日志（不输出 `env` 值、`args` 项或底层环境变量异常原消息）、关闭会话与子进程，其余 server 照常、不阻断启动（`McpServerCatalog.exists` 保持为 `true`）。

#### (2) `McpToolAdapter` 子模块

把 MCP Tool 适配成 `AgentOSTool` 接口，再自适配成 Spring AI 的 ToolCallback 进入手动循环的 toolCallbacks（适配路径定案：候选二，`spike/008-mcp/README.md` 的 D5 决议）。**暴露名全名方案（Q2c 裁决，2026-09-23）：** MCP 工具对外暴露名一律 `<server 名>__<工具名>`（双下划线分隔；`__` 在各家 LLM 协议的工具名白名单 `a-zA-Z0-9_-` 内，`#` 一类字符会令每次带工具列表的请求被拒）。适配层注册时存映射（暴露名 → server 会话 + 原始工具名），调用按映射转发、不做字符串切分；配套防回归测试断言"全名进、原始名出"（落位见各阶段实施计划）。**注册期校验（失败一律"跳过 + 记日志、不阻断启动"，对齐 D7 口径）：** ① `mcp-servers.yaml` 加载时校验 server 名——字符集 `[a-z0-9-_]`、长度 ≤24、禁含 `__`、禁以 `_` 结尾（保证"全名中第一个 `__` 即分隔符"严格成立）、同名条目后条跳过；② 拼出的最终暴露名做 LLM 字符集与长度校验（精确白名单实施期对实际接入的 LLM 协议核实、Spring AI 透传不改动），超限或含非法字符的该工具跳过；③ 注册时最终唯一性断言保留——作为最终防御性断言，MCP 工具若与内置或方式三工具撞名则 MCP 工具跳过（正常经单条校验后内置与方式三均不含 `__`，不会与 MCP 暴露名撞名）；撞名按来源优先级在收齐三路候选后一次判定、不按注册先后（内置与方式三之间、同来源内部的撞名处置见 `6.6 ToolRegistry`）。Tool 调用时通过 MCP 协议（JSON-RPC over stdio；SSE 传输放扩展阶段，D2 决议）转发给对应 MCP server 执行，结果包装成 `ToolResult` 返回：成功拼接全部 text 段；server 业务错（isError）与坏参数 → 不可重试；超时 → 可重试（判定需遍历异常 cause 链找 TimeoutException，D4/D7 附）。

### 6.5 Plugin Tool 方式三：写 Java Spring Bean

用 Spring AI `@Tool` 注解标注 Java 方法，AgentOS 启动时自动扫描注册。工程量最大但集成深度最好，适合需要直接调用企业内部 Java 服务、复用现有 Spring Bean、跟 Spring Security 集成做权限控制的场景。运行形态跟内置 Tool 一样——直接在进程内调用 Java 方法，不走 MCP 协议、不起独立进程、不序列化，性能最好；写法不同：方式三标 `@Tool` 注解、schema 由 Spring AI 生成，内置 Tool 实现五方法接口、schema 手写（见 ``(4) 决策四：Tool 注册机制以 `AgentOSTool` 抽象层为主干`` 与 `6.1 AgentOSTool 抽象`）。

### 6.6 ToolRegistry

统一管理所有 Tool。三路工具三条注册通道：内置 Tool 以实现 `AgentOSTool` 接口的 Bean 直接注册（不经 `@Tool` 扫描）；方式三 Plugin Tool 由 Spring 容器扫描 `@Tool` 注解的方法、包装注册（schema 由注解生成，见 ``(4) 决策四：Tool 注册机制以 `AgentOSTool` 抽象层为主干``）；方式二 MCP 工具由 `McpClientService` 启动连接后经 `McpToolAdapter` 包装注册，暴露名 `<server 名>__<工具名>`（见 `6.4 Plugin Tool 方式二：自己写 MCP server`）。**工具子集规则（Q2 裁决，2026-09-23）：** `tools` 字段只认内置与方式三裸名——缺省（不写或为空）= 全部内置与方式三工具可见，显式列举即收窄；`mcp-servers` 字段声明的 server，其全部工具整组并入子集（server 内按工具收窄归扩展阶段 Tool Policy）。子集在每次使用（组装 prompt 与查找）时现算、不缓存——启动期被跳过的 server/工具天然不在子集内。缺省开放的取舍显式声明：`tools` 字段的作者是配置 Agent 的可信管理员（可信方），与 `SandboxChecker`"未知动作默认拒绝"（防运行时模型误操作、不可信方，见 `6.7 Sandbox 检查`）威胁模型不同，两者失败方向允许相反。`ToolRegistry` 实现 `agentos-core` 的 `ToolCatalog` 查找与列表契约（三路注册通道与工具子集规则不变）——core 侧只经该接口做 Tool 查找/组装/过滤/校验，注册职责仍在本模块（与 `10. 项目工程结构`（tool 行）同口径）。

`ToolDescriptor`（`agentos-core` 新增，不可变记录类型）字段恰四项：`name` / `description` / `source` / `sourceName`；不含 `inputSchema`，也不持有 `AgentOSTool` 引用。`source` 的类型是新枚举 `ToolSource`，常量 `BUILTIN` / `BEAN` / `MCP` 恰三个，与三路注册通道一一对应；`agentos-core` 不为该枚举或描述符挂任何 JSON 注解。`sourceName` 的类型是 `Optional<String>`：内置与 Bean 写空 `Optional`，MCP 写 server 名；`sourceName` 的 `null` 形态只出现在 `GET /api/v1/tools` 的 JSON 响应里，由 `agentos-web` 的响应装配处把空 `Optional` 映射成 `null`、键不省略（api.md - `§2 通用规则`）。`description` 的可空是工具本体描述的逐字透传，保持 `String`。`ToolDescriptor` 不被 `agentos-core` 序列化，`Optional` 不带来序列化问题。

`ToolCatalog` 恰两个方法。查找：`Optional<AgentOSTool> find(String name)`，作用域是当前 Profile 的工具子集——**子集由实现自取**：`ToolRegistry` 的查找实现自读 `ProfileContext` 取当前 Profile，再现算子集；签名不增参数，也不按名重查 `ProfileRegistry`；`ProfileContext` 为空时并入「没有」，查找返回空 `Optional`。列表：`List<ToolDescriptor> list()`，语义是「按实例全量、结果与请求的 Profile 无关」。查找返回 `Optional<AgentOSTool>`，列表返回描述符清单。「命中但不在当前子集」与「不在注册表」两处都返回空 `Optional`；`ToolCatalog` 不构造 `ToolResult`。

`ToolRegistry` 的登记项恰三元组（`AgentOSTool`、`ToolSource`、`Optional<String> sourceName`）：注册入口收这三项，不收 name 与 description；注册键由实现从 `getName()` 派生——键不算第四个登记字段。来源名与描述符字段同型：注册时一次传入，列表时透传，不另做包装转换；来源只在注册期由注册通道传入一次，列描述符时不重新推断。注册期按通道判来源名，三条断言：`BUILTIN` 的来源名为空 `Optional`、`BEAN` 的来源名为空 `Optional`、`MCP` 的来源名非空白；断言不成立时统一处置：该工具不注册、记 ERROR、不阻断启动，其余工具照常注册——这是「注册时失败」的唯一含义，不是「启动失败」。不设三条具名注册方法（内置 / Bean / MCP 各一个）：非法组合在类型层不可表达，但三条断言会退化成不可达代码；单入口加运行期断言是让该判据有实义的唯一形状。`6.4 Plugin Tool 方式二：自己写 MCP server` 的 MCP 专属注册期校验保留原地，与本节三条来源断言不重叠。

**撞名处置（2026-12-01 裁决，2026-12-02 与 2026-12-03 补正）。** 三路通道的来源优先级固定为内置（`BUILTIN`）、方式三（`BEAN`）、MCP（`MCP`）。两个工具的注册键相同即撞名。不同来源撞名时，优先级低的一方不注册——内置与方式三撞名，方式三跳过；内置或方式三与 MCP 撞名（作为最终防御性兜底，正常经单条校验后内置与方式三均不含 `__`，不会与 MCP 暴露名撞名），MCP 跳过（即 `6.4 Plugin Tool 方式二：自己写 MCP server` 的 (2) 注册期校验 ③ 的既有口径）。规则按来源的优先级定，不按注册时间定：注册先后不改变结论；判定在收齐三路候选后按名字一次做完，不逐条注册、不边注册边移出（候选收集与批量定案完成后再经本节第 4 段三元组单入口一次落注册，核心阶段定案后不再增删）。三路候选先逐个过单条校验——本节的三条来源名断言、`6.4 Plugin Tool 方式二：自己写 MCP server` 的 (2) 注册期校验 ②，以及方式三工具名禁含 `__`（`__` 保留为 MCP 工具暴露名分隔符，含 `__` 的方式三候选按单条校验失败记 ERROR 丢弃，日志含工具名、来源 `BEAN` 及业务 Bean 类名与方法名，不阻断启动）——未通过的候选按各自既有口径处置、不进入撞名判定。同来源撞名——两个及以上方式三工具同名，或同一 MCP server 的 `tools/list` 返回两个及以上同名工具——时该名字下的全部候选（含该最高来源档及任何低档候选）都不注册，不选赢家；该 MCP server 其余不重名的工具照常注册。九个内置工具名（`6.2 内置 Tool（九个）` 的「内置 Tool 入参表（九个）」）是保留名，方式三不得占用；要提供替代实现，另取工具名——核心阶段不支持方式三覆盖内置工具，依据是 Sandbox 白名单只覆盖内置 Tool（`6.7 Sandbox 检查` 的 (3)），覆盖后内置名下的调用会绕过白名单。处置与来源名断言失败同款：该工具不注册、记 ERROR、不阻断启动，其余工具照常注册。每个被跳过的工具记一条 ERROR，含工具名、被跳过方的来源与标识（内置写 `BUILTIN`；方式三写业务 Bean 的类名与方法名，如 `OrderService#query`，由 `agentos-tool` 内部适配器经包内可见机制提供，不改 `AgentOSTool` 接口与本节三元组登记项；MCP 写 server 名加该 server 内的原始工具名）与胜出方的来源；同来源撞名没有胜出方（含高档同来源撞名连带落选的低档候选），每条写被跳过方的标识并注明无胜出方。胜出方为内置时另附一句「点名了该工具名的 Agent 将使用内置版本」，日志不附受影响的 Agent 名单。点名了被跳过工具的 Agent 由既有校验决定：内置胜出时该名已注册，Agent 照常注册、拿到的是内置工具；同来源都跳过时该名未注册，把它写进 `tools` 的 Agent 按 `8.2 Profile 配置` 的 (1) 既有校验不注册。被撞名跳过的工具不在 `list()` 的结果里。核心阶段工具只在启动期注册，运行期注册工具下的撞名不在本条范围。启动期固定次序：全部五个核心不可变配置对象（含 `AgentOSTimeoutProperties`）先由 `agentos-boot` 经 `Spring Boot` `Binder` 在配置绑定期完成绑定与预检；全部单例 Bean 就绪之后、嵌入式 Web 容器开放监听流量之前，由归属 `agentos-boot` 的统一启动协调器（`SmartInitializingSingleton`；`McpClientService`、`ToolRegistry`、`AgentLoader` 禁止在构造器、`@PostConstruct` 或 `InitializingBean` 自初始化）按四步顺序驱动——① `McpClientService`（含 `tool < initialization-timeout` WARN、读取 `mcp-servers.yaml`、固化 `McpServerConfig` 与 `McpServerCatalog` 快照并完成各 server 连接与 `tools/list`）→ ② `ToolRegistry` 逐个过单条校验（方式三 Bean 经 `AopUtils.getTargetClass` 取业务原类防代理失真）→ ③ `ToolRegistry` 按本段批量定案并落注册 → ④ `AgentLoader` 启动扫描 `.agentos/agents/` 并注册 Profile——前三步全部先于 `8.2 Profile 配置` 的 (1) 的启动扫描；MCP server 连接失败或 `tools/list` 失败的，该 server 不出候选，判定与落注册照常进行、不等待不重试。

列表逐条读工具本体，填 `name` 与 `description`；不过滤、不带 schema。列表的「全量」指注册表内全量，不含被断言挡下的工具。`description` 逐字透传 `getDescription()` 的结果，可以为 `null`；注册期不校验它（三条断言只覆盖来源名，不加第四条），api.md - `§2 通用规则` 的可空策略允许值为 `null`、键不省略。`list()` 不约定顺序：判据不依赖顺序，实现可返回注册顺序；把顺序写进契约会把撞名跳过与 MCP 启动顺序渗进对外输出，下游若需要确定性输出，另行裁决。

### 6.7 Sandbox 检查

Sandbox 遵循"接口先行"原则：先定一个不携带任何实现细节的抽象接口，核心阶段只在接口后面挂一档实现，未来加重隔离方案时只新增实现类，不改接口、不改调用方。模块归属注记：core 的 `ToolExecutor` 在执行入口经 core 定义的 `SandboxCheck` 接口触发校验，本节 `SandboxChecker` 实现该接口（void + 抛异常同步调用，与 `ToolCatalog` 同模式——契约归 core、实现归能力模块；与 `10. 项目工程结构`（tool 行）同口径）。

#### (1) `SandboxCheck` 接口

只有一个方法，表达"在受控环境里执行一个动作"这个意图：

```text
SandboxCheck.check(SandboxAction action, ParsedTarget target)   # 返回 void；校验失败抛 SandboxViolationException

SandboxAction  = { type: ActionType, target: String, args: String[], headers: Map<String, String> }
ActionType     = FILE_READ | FILE_WRITE | SHELL_COMMAND | HTTP_REQUEST | NOTIFY
# target / args / headers 的语义随 type 解释：
#   FILE_READ / FILE_WRITE → target=路径，args=空，headers=空映射
#   SHELL_COMMAND          → target=可执行文件绝对路径，args=参数数组（两者合成完整 argv，不经 Shell 解释），
#                            headers=空映射
#   HTTP_REQUEST           → target=完整 URL，args=[HTTP 方法]（大写，如 GET / POST），
#                            headers=请求头映射
#   NOTIFY                 → target=webhook URL，args=空，headers=空映射
```

**URL 解析与分类（`TargetParser`）。** URL 解析与分类统一由 `agentos-core` 的 `TargetParser` 承担：它是唯一的 URL 解析入口，只依赖 JDK、不引三方库（`agentos-core` 是纯契约层）。`TargetParser` 只保留一个方法 `parse(String url, String base)`。`base` 可空：`base == null` 即首跳，`base != null` 即逐跳。不新增模式参数。`parse` 不收动作类型，不抛异常，不返回 `null`，返回值恒为 `ParsedTarget`。`parse` 永不产出 `NOT_APPLICABLE`。`SandboxCheck.check` 不重新解析 URL，只消费解析结果 `ParsedTarget`。`TargetParser` 不为普通域名做 DNS 解析（不调用 `InetAddress.getByName`），只对匹配 IPv4 / IPv6 字面量模式的候选做形态判定（判断是否为 IP 字面量），不解析地址、不判断是否私网。`ParsedTarget` 与 `TargetParser` 同包：`ParsedTarget` 的构造器私有，防止 Tool 自己构造 `INVALID` / `IP_LITERAL` 绕过分类；`NAMED` / `IP_LITERAL` / `INVALID` 三种解析产物经包内可见的静态工厂构造、由 `TargetParser` 调用；公开面只有 `notApplicable()`——它是唯一的公开工厂、无参、只产 `NOT_APPLICABLE`。字段六项：

| 字段 | 类型 | 语义 |
|---|---|---|
| `kind` | `DomainKind` | `NOT_APPLICABLE` / `NAMED` / `IP_LITERAL` / `INVALID` |
| `host` | `String` | 原始 host（IP 形式保留 IP 字面量）；非 URL 动作为空字符串。**仅供排障日志，不进入审计、不参与白名单匹配（匹配用 `domain`）** |
| `domain` | `String` | 规范化域名；`IP_LITERAL` / `INVALID` / `NOT_APPLICABLE` 为空字符串 |
| `error` | `String` | `INVALID` 时的原因码，取**封闭值集**（`URL_UNPARSEABLE` / `SCHEME_NOT_ALLOWED` / `USERINFO_PRESENT` / `HOST_EMPTY`），禁未知值；其他情况为 `null` |
| `raw` | `String` | 本跳发请求的绝对地址，同时是下一跳的 `base` |
| `redacted` | `String` | 形如 `scheme://host/path`，审计链用；此处的 host 指授权串中的主机部分、含端口，与 `ParsedTarget.host` 不是同一个值 |

四种取值的含义：`NAMED`＝目标 host 为域名形式；`IP_LITERAL`＝目标 host 为 IP 字面量（IPv4 / IPv6）；`INVALID`＝URL 解析或校验失败；`NOT_APPLICABLE`＝非 URL 类动作（文件 / Shell）。

`raw` 与 `redacted` 在 `INVALID` / `NOT_APPLICABLE` 两态为空串，与 `domain` 同款；首跳 `USERINFO_PRESENT` 时 `raw` 也置空；成功态（`NAMED` / `IP_LITERAL`）两字段非空。

`host` 仅用于 `ToolExecutor` 的排障日志（DEBUG 级）——不进入模型上下文、不落审计、不参与白名单匹配；日志内容与格式属实现细节，实施期定。

`check` 只读 `kind` 与 `domain`；`host` 只供 `ToolExecutor` 的 DEBUG 日志；`error` 由 `ToolExecutor` 在 `check` 之前短路消费。`raw` 的正式用途是发请求；除「审计 URL 脱敏开关（定义见本节 ``(2) `SandboxChecker`（核心阶段唯一实现）`` 的审计入参脱敏段）关闭时 `HTTP_REQUEST` 的 `input_json` 记 `raw`」这一处外，`raw` 不写日志、不进审计。NOTIFY 的 `raw` 不写日志、不进审计、不作 `execute` 的入参依据。该开关只决定 `input_json` 里请求 URL 记 `raw` 还是 `redacted`（开启记 `redacted`，关闭记 `raw`），只适用于解析成功、带 URL 的 `HTTP_REQUEST` 调用；NOTIFY 的 `input_json` 只记 `{content, channel}`，不含 URL，因此该开关在 NOTIFY 调用上没有可切换的对象。

`raw` 与 `redacted` 都用未解码形态拼；`redacted` 由协议、去 userinfo 的授权串与原始路径拼出，不拿 `ParsedTarget.host` 拼——该字段的字段表口径是「原始 host，仅供排障日志，不进入审计、不参与白名单匹配」，把审计里的主机退回一个明确不进审计的字段是用途错配，与去端口与否无关。段内所称「原始路径」指未百分号解码形态，逐跳取点段消去后的路径。逐跳（`base != null`）的 `raw` 与 `redacted` 均由点段消去后的绝对地址生成，逐跳审计形态不含 `.` / `..` 点段（首跳不经第 0 步，沿用原七步入参形态）。三处同源，一律按「协议 + 去 userinfo 后保留端口与 IPv6 方括号的授权串 + 路径」生成：`ParsedTarget.redacted`、`RedirectHop.url`、`RedirectResult.failureLocation`（2026-11-15 用户裁决：审计地址三处保留端口）。`failureLocation` 的取值按解析结果钉死，不按「有 `redacted` 就取 `redacted`」的通用取法：`parse` 返回 `NAMED` / `IP_LITERAL` 时取 `redacted`；`kind == INVALID`（`URL_UNPARSEABLE` / `HOST_EMPTY` / `SCHEME_NOT_ALLOWED` 任一）时取 `null`；`Location` 缺失或空串（走规则 1，不调 `parse`）时取 `null`——`redacted` 在 `INVALID` 态为空串，直接取它会让 `failureLocation` 成为空串而不是 `null`。`failureLocation` 存失败跳 `Location` 解析后的绝对地址的脱敏形态、不存原值：相对 `Location` 先以当前跳的 `raw` 为 base 经同一入口解析成绝对地址，再按三处同源规则生成脱敏形态；`Location` 不可解析时仍为 `null`。

**第 0 步：逐跳的三条规则（只作用于逐跳，`base != null`）。** 逐跳解析引入第 0 步，三条规则列全如下；三条规则只作用于逐跳（`base != null`），首跳不经第 0 步、沿用入参形态。规则 1（`Location` 可用性）的判定归 `HttpRedirectExecutor`，`parse` 只执行规则 2、3；规则 1 只覆盖重定向集合 `{301, 302, 303, 307, 308}` 内 3xx。
   - 规则 1（`Location` 可用性，判定归 `HttpRedirectExecutor`）：先后次序为五步：① 策略判定（可否跟随）→ ② `Location` 可用性（`NO_LOCATION`）→ ③ 调 `parse(location, currentUrl)` → ④ `kind == INVALID` 的逐跳失败映射（`SCHEME_NOT_ALLOWED` / `NO_LOCATION`）→ ⑤ `max-redirect` 上限判定（`TOO_MANY_REDIRECTS`）。`Location` 缺失或为空串时，确定性失败 `NO_LOCATION`，`retryable=false`，不跟随、不调 `parse`；理由是 `Location` 为空，没有可解析的对象。策略判定见 `6.2 内置 Tool（九个）` 的 ②。`http_post` 收到 301/302 且 `Location` 为空时报 `REDIRECT_METHOD_NOT_PRESERVED`（错误信息含状态码），不报 `NO_LOCATION`（先策略判定、后可用性判定）。
   - 规则 2（首个字符为 `?` 的引用）：取 base 的 scheme 与 authority（含 userinfo）原样、base 的完整路径、替换查询串；base 的片段丢弃、引用自带的片段保留。触发条件按引用的首个字符为 `?` 读；重组产物同过点段消去（RFC 3986 5.2.4）。
   - 规则 3（其余引用）：交给 `URI.resolve(base, location)`，再做一步点段消去（按 RFC 3986 5.2.4：只处理 path 段，消去 `.` 段与 `..` 段，越出根的 `..` 直接丢弃），然后走原七步；规则 2 的重组产物同过该步。相对引用允许按 RFC 3986 更换主机与协议（网络路径引用 `//host/p` 同样按规则 3 交 `URI.resolve`，不额外收窄；域名白名单仅校验首跳的口径见 `6.2 内置 Tool（九个）` 的 ②）。`parse` 的 JDK 解析异常一律在入口捕获，不向外抛：`url == null`、`base` 构造 `URI` 失败（`URISyntaxException`）、`URI.resolve` 抛出的 `IllegalArgumentException`（包括 `location` 含未转义空格等非法字符）统一归入 `INVALID` 且 `error=URL_UNPARSEABLE`。`URI.resolve` 成功后的绝对地址仍走原七步，第 1 步 `new URI` 的失败映射不变。逐跳侧 `URL_UNPARSEABLE` 按既有失败映射落 `NO_LOCATION`；首跳侧由 `ToolExecutor` 在 `check` 前按确定性失败处理。`base` 在逐跳路径上恒为上一跳成功解析的 `raw`、在首跳与注册期校验为 `null`，`base` 非法不可达；`url == null` 在三种调用形态下不可达（入参 schema 校验、规则 1 的 `Location` 可用性判定、注册期校验均先挡住）。两条按防御性兜底写，不读成新增失败路径。
   - 钉死句：RFC 3986 为规范依据，`URI.resolve` 为实现手段，已知偏离以规则 2 与点段消去修正。边界注记：空 `Location` 已由规则 1 在 `parse` 前直接落 `NO_LOCATION`，刻意不按 RFC 3986 解析。
   - 逐跳（`base != null`）的绝对地址只由 `TargetParser.parse` 内部经 `URI.resolve` 或第 0 步规则 2 的组件重组，并经统一的点段消去（RFC 3986 5.2.4，只处理 path 段）产出；执行器与调用方只消费该产物，不另写拼接；首跳沿用入参形态，不适用本句。

**解析与分类七步（顺序不可调换）。**

1. `new URI(url)` 解析；失败 → `INVALID`，`error=URL_UNPARSEABLE`。
2. `scheme` 先转小写；不是 `http` / `https` → `INVALID`，`error=SCHEME_NOT_ALLOWED`（`ParsedTarget` 侧）。
3. userinfo 判定（必须先于 host 提取）：取 `URI.getRawAuthority()`（原始授权串，不做百分号解码）。值为 `null` → 无 userinfo；含 `@` → 有 userinfo，`INVALID`，`error=USERINFO_PRESENT`。本步带模式条件：首跳拒绝（`INVALID` + `USERINFO_PRESENT`）、逐跳不拒绝、不剥离。
   - 不得用 `URI.getUserInfo()`：JDK 21.0.10 实测，它与 `getHost()` 同生共死——host 解析失败时 `getUserInfo()` 返回 `null`。`http://user@0x7f.0.0.1/` 的 `getUserInfo()` 为 `null`，但原始授权串是 `user@0x7f.0.0.1`，确实含 userinfo；用它判定会放行这一类。
   - 不得用已解码的 `URI.getAuthority()`：`http://exa%40mple.com/` 解码后是 `exa@mple.com`，会被误判成 userinfo；它的真实问题是 host 不可解析，应报 `HOST_EMPTY`。
   - 本步必须先于 host 提取：否则首跳含 `@` 且 `getHost()` 为空的地址（如 `http://user@0x7f.0.0.1/`）会先进入第 4 步 ② 的 `@` 前置判断按 `INVALID` + `HOST_EMPTY` 短路，拿不到首跳应报的 `USERINFO_PRESENT`。
4. host 提取（两分支）：
   - ① `URI.getHost()` 非空 → 采用。
   - ② 为空 → 取 `URI.getRawAuthority()`（原始授权串）；为 `null` → `INVALID`，`error=HOST_EMPTY`。再取其 host 部分：在 `URI.getRawAuthority()` 为 `null` 的判定之后、剥端口之前，先判该串是否含 `@`——含 `@` 即 `INVALID`，`error=HOST_EMPTY`（fail-closed）短路，不剥端口、不跑回退正则（该判断仅逐跳可达：首跳由第 3 步拦下、逐跳由上句 `@` 前置判断拦下；不新增原因码、不产出 `USERINFO_PRESENT`）；不含 `@` 才按防御式处理，先剥端口（首个 `:` 之前的部分；IPv6 字面量带方括号时整体保留）。该候选仅当匹配正则 `(?i)^[0-9a-fx]+(\.[0-9a-fx]*)+$`（大小写不敏感，只含十六进制字符、`x` 与点号，且至少含一个点号；尾点允许，由第 5 步归一化剥离）时采用——即只对「含点号的类 IP 串」回退，容纳 JDK 用 IPv4 解析器校验失败而返回 null 的情形（如 `0x7f.0.0.1`、`127.0.0.1.`、`1.2.3.4.5`、`256.1.1.1`）。候选含非法字符（如 `_`）或非 ASCII 时不匹配 → `INVALID`，`error=HOST_EMPTY`（fail-closed）。回退不做任何 IP 规范化：候选原样进入第 5 步，不折算、不改写其数值形式。
5. 归一化（两分支同处理）：转小写 → 去尾点（恰一个）→ 结果为空 → `INVALID`，`error=HOST_EMPTY`。
6. 归一化后的 host 判为 `IP_LITERAL` 的条件：① 合法 IPv4 点分四段——每段为 1~3 位 ASCII 十进制数字、**无前导零**（`0` 单字符本身除外）、数值 0~255；或 ② IPv6 字面量（可带方括号）→ `IP_LITERAL`，`domain` 为空。前导零写法（如 `010.0.0.1`、`127.000.000.001`）不满足 ①，按第 7 步判 `NAMED`、必须命中白名单。
7. 其余 → `NAMED`，`domain` = 归一化后的 host。非规范数字写法（如 `2130706433`、`0x7f.0.0.1`）不满足第 6 步的条件，同样落 `NAMED`、必须命中白名单。

> **返回值契约：** `check` 返回 void、失败走异常，是刻意设计——不设 boolean 返回值，调用方就没有"漏判返回值即静默放行"的失败模式：想忽略校验结果都不行。
>
> ActionType 取五值（文件读 / 文件写 / Shell 命令 / HTTP 请求 / 通知推送）——文件读写分开便于未来按读/写分权限；`SandboxChecker` 的 `check` 把 `FILE_READ`、`FILE_WRITE` 两 case 同路由到 `checkFilePath`。
>
> `args` 是通用多操作数槽位、不限定归属类型，语义随 ActionType 各自定义——`SHELL_COMMAND` 与 `HTTP_REQUEST` 填用（后者以 `args[0]` 承载 HTTP 方法），其余类型传空列表；未来新动作类型若需要多操作数，直接复用本字段、不改接口结构（枚举加值、字段复用都是只加不改的兼容演进）。
>
> `headers` 是请求头槽位，只由 `HTTP_REQUEST` 填用，其余类型传空映射。`SandboxChecker` 不自行解析 URL——解析与分类由 `TargetParser` 前置完成，`check` 只消费 `ParsedTarget`。
>
> 构造纪律：`SandboxAction` 一律经静态工厂方法构造（按动作类型各一个，如 `fileRead(path)` / `shell(executable, argv)` / `httpRequest(method, url, headers)` / `notify(url)`），不经裸构造器——SandboxAction 是 record，未来加组件会改构造器签名，走工厂的调用方零改动、编译错误只指向工厂方法一处。

接口签名里不出现"白名单""容器镜像""VM 配置"这类某一档实现特有的词——用最重的 microVM 实现去反向套这个签名，也应该能干净套入，这是校验接口是否中立的办法。

#### (2) `SandboxChecker`（核心阶段唯一实现）

配置在 `application.yaml` 的 `agentos.sandbox.*`（由 `agentos-core` 不可变配置对象 `AgentOSSandboxProperties` 承载、配置期保持纯词法校验不查磁盘 `toRealPath()`，审计脱敏键 `agentos.audit.url-redaction` 由 `AgentOSAuditProperties` 承载，构造期校验规则见 `8.8 配置与密钥加载`；含 `agentos.sandbox.file.allowed-paths`、`agentos.sandbox.shell.allowed-commands`、`agentos.sandbox.http.allowed-domains`、`agentos.sandbox.notify.allowed-domains`，另含 `agentos.sandbox.http.max-redirect`——取值 `0..20`，`0` 表示不跟随重定向，非法值启动失败；全局生效、不放进 `Profile`、不支持按 Agent 覆盖；该键由执行层 `HttpRedirectExecutor` 读取），内部按 `ActionType` 路由到四个私有校验方法：

- `checkFilePath`（`agentos.sandbox.file.allowed-paths` 的 glob 匹配 + 规范路径解析；规则见本节后文的「文件路径白名单」段）
- `checkShellCommand`（`agentos.sandbox.shell.allowed-commands` 的每一项是可执行文件的绝对路径、不支持通配；取 `SandboxAction.target` 用 `toRealPath()` 解析为规范绝对路径后逐项精确匹配，不一致即拒绝。解释器仅在管理员显式列入时允许，并授予宿主机进程权限。参数数组（`SandboxAction.args`）不校验——解释器一旦列入白名单即视为放通其全部文件/网络行为，文件路径白名单对其不生效；列入解释器属高危运维决策，补偿控制放在操作系统层：运维给 AgentOS 进程只授予必需的工作区读写权限，用进程身份限制可触达的目录。"参数不校验"是本档实现的选择、不是接口的缺失：args 已随 SandboxAction 进入接口，未来收紧校验时接口零改动。`toRealPath()` 失败（目标不存在、无权限、不是普通文件）抛 `SandboxViolationException`，message 含可执行文件路径与原因，不含环境变量或密钥）
- `checkHttpUrl`（按两步校验（动作形状 + 域名白名单，匹配规则见本节后文）；URL 解析与分类已由 `TargetParser` 前置完成）
- `checkNotifyUrl`（按两步校验（动作形状 + 通知域名白名单）；校验独立的 `agentos.sandbox.notify.allowed-domains`，不复用 `agentos.sandbox.http.allowed-domains`，没有 GET 豁免；URL 解析与分类已由 `TargetParser` 前置完成；配置为裸 `*` 时启动日志打 `WARN`）

**文件路径白名单（`checkFilePath` 细则）**

`agentos.sandbox.file.allowed-paths` 的每一项是一条绝对路径模式，支持两种通配符：`*` 单段内任意字符、不跨路径分隔符（`/data/*` 匹配 `/data/a.log`，不匹配 `/data/sub/a.log`）；`**` 跨段任意字符（含零段），必须独占一段。其余 glob 元字符（`?`、`[`、`]`、`{`、`}`）在加载时自动转义为字面量，不作为通配符。

配置期五条：①必须是绝对路径，相对路径拒配；②含 `..` 段的模式拒配；③拒绝「仅根 + 通配」——根之后必须至少有一个不含 `*` / `**` 的字面段（Linux 拒配 `*`、`/*`、`/**`、`/*/*`；Windows 拒配 `C:\*`、`\*`、`C:*`、`\\server\share\*`）；④`**` 必须独占一段，`a**b` 这种嵌入形式拒配；⑤支持头、中、尾与多个通配符，例如 `/data/*/logs/**/*.log`。

模式解析纪律：不手工替换分隔符；用 `java.nio.file.Path` 解析模式；绝对路径判定、根提取、段切分全部走 `Path` API；分隔符取 `FileSystems.getDefault().getSeparator()`。同一套规则在 Linux 与 Windows 上都成立，且不误伤 Linux 上带反斜杠的文件名。兼容性仍为 Linux-only：实现平台无关，但不承诺、不验收 Windows。

匹配期七条：①目标存在时对本体做 `toRealPath()` 解析，得到规范路径；②目标不存在、动作为 `FILE_WRITE`、且能找到已存在的祖先目录时，对该祖先目录做 `toRealPath()`，再拼回剩余相对段（剩余段禁含 `..`），得到规范路径；③其余目标不存在的情形（`FILE_READ`、`list_dir`、或 `FILE_WRITE` 找不到任何已存在的祖先目录）抛 `SandboxViolationException`、只抛该异常，不抛未分类异常；④请求路径必须是绝对路径，相对路径抛 `SandboxViolationException`、message 提示模型改用绝对路径；⑤用平台分隔符切段、逐段匹配；⑥通配符不匹配以 `.` 开头的段，除非模式中该段本身以 `.` 开头——例如 `/home/agent/**` 不匹配 `/home/agent/.ssh/id_rsa`，`/home/agent/.config/*` 合法；⑦大小写敏感性按平台判定：Linux 敏感，Windows 与 macOS 不敏感，macOS 用文件系统探测决定、不只依赖 `os.name`。

竞态：核心阶段不做竞态处理。校验与使用之间存在时间窗口，本机并发写者不在威胁模型内。解释器路径保留及其影响见本节 `checkShellCommand` 条目；补偿控制（操作系统层的目录权限）同在该条目说明。竞态加固登记为扩展阶段，与受控执行隔离一并设计。

已知限制：不支持转义。文件名本身含 `*` 时无法精确点名；路径中的 `*` 一律按通配符解释。需要约束这类文件时，只能缩小目录范围间接实现。

**当前 Agent 目录隐式放行（2026-10-25 裁决，只读）。** `SandboxChecker` 在切段逐项匹配之前先做一次判断：规范路径是否位于当前 Agent 目录之下（含等于该目录本身）；是则直接放行，不再要求命中 `agentos.sandbox.file.allowed-paths`。本判断固定插在匹配期第 ④ 条（绝对路径校验）之后、第 ⑤ 条（切段逐项匹配）之前执行：命中即放行返回、不进入第 ⑤–⑦ 条的白名单匹配，未命中继续按第 ⑤–⑦ 条走白名单（匹配期编号不重排）。本规则只适用于 `FILE_READ`（含 `list_dir`）；`FILE_WRITE` 不适用，写自己的目录仍要求命中白名单。

当前 Agent 目录 = `<进程工作目录>/.agentos/agents/<Agent 名>/`：进程工作目录即进程启动所在的目录，`.agentos/` 相对它解析（工作区文件一律按相对路径定位，见 `8.1 工作区初始化`；不设工作区路径配置项，若未来引入须同步修订本条；DemandAnalysis.md - `2. 术语和概念` 的 Workspace（工作区）默认指 `.agentos/`，与本条锚点是两个层次）；`<Agent 名>` 即 `ProfileContext` 当前 Profile 的 `name`，启动校验保证其等于 Agent 目录名（见 `8.2 Profile 配置`）。Agent 目录的规范路径在每次校验时现算；目录不存在、目录规范路径解析失败（视同目录不存在，如祖先目录权限不足或软连接环）、或 `ProfileContext` 为空时不适用本规则，回退白名单。

判定基于 `toRealPath()` 后的规范路径，前缀比较按段逐段比对、不做字符串前缀拼接（字符串前缀会把 `agents/foo` 误判为 `agents/foo-bar` 的前缀）；每段的大小写按匹配期第 ⑦ 条的平台规则（Linux 敏感，Windows 与 macOS 不敏感，macOS 用文件系统探测决定、不只依赖 `os.name`），不用 `Path.startsWith` 的默认实现——其大小写行为随平台实现类变化，且实现不得依赖 `toRealPath()` 在大小写不敏感文件系统上的偶然归一化。指向 `.agentos/skills/` 的软连接不被本规则放行，仍需 `skills/` 白名单；含 `..` 的请求经规范路径解析后落在 Agent 目录之外的，也不放行。Agent 目录本身是软连接时（先按不跟随软连接判定目录非软连接再算规范路径，见 `8.1 工作区初始化` 与 `8.2 Profile 配置`），本规则不适用、回退白名单（隐式放行不覆盖软连接的目标目录）。本规则不做匹配期第 ⑥ 条的 dotfile 排除——该条是白名单通配符匹配的防护规则，本规则的授权基准是「自己的定义目录整体」，自己目录内的 dotfile 一并放行（2026-10-27 裁决）。

两条相邻边界：记忆档 `.agentos/memory/<Agent 名>/` 在工作区内但不在 Agent 目录下，不适用本规则——记忆读写走 `save_memory` / `recall_memory`（`sandboxActions` 申报空清单、不经 `checkFilePath`，见 `(3) 校验挂载点（单一咽喉）` 的 MemoryTools 条目），`read_file` 直读记忆档仍按白名单判定；`scripts/` 在 Agent 目录内，`read_file` 读脚本原文适用本规则，脚本执行走 `SHELL_COMMAND`（`checkShellCommand` 可执行文件白名单）、不经本规则——「能读」不蕴含「能跑」。本规则只覆盖当前 Agent 自己的目录，其它 Agent 目录仍需显式白名单。失败方向不变：既不命中本规则、也不命中白名单的路径，抛 `SandboxViolationException`。这是与 GET 豁免同类的已接受取舍：Agent 的 `REFERENCE.md`、`scripts/`、数据文件都在自己目录下，逐个配白名单不可维护，而全局配 `agents/**` 会允许同实例 Agent 互读——把授权面限定在「自己的定义目录、且只读」是两者的平衡；按 Agent 收窄与写放行留待扩展阶段与 Tool Policy 一并设计。

> **隐式放行的已知限制（硬链接与绑定挂载）：** 本规则按路径判定授权、不识别 inode。硬链接与绑定挂载不改变路径形态，`toRealPath()` 不解析它们——自己目录内出现指向外部内容的硬链接或挂载点时，按「位于自己目录之下」放行；自己目录外的路径，不因硬链接指向自己目录内的文件而放行。目录内容由工作区管理员负责（与白名单配置同一信任级）；inode 级控制核心阶段不做，登记为已知限制。运维配套提示：不应把密钥等凭证放进 Agent 目录——本规则对该目录整体放行，含以 `.` 开头的文件。

配套防回归测试（以注入「当前 Agent 目录」的方式覆盖，不依赖装配接线；落位见各阶段实施计划）：

| # | 场景 | 期望 |
|---|---|---|
| 1 | 读自己目录内的文件（如 `REFERENCE.md`），白名单为空 | 放行 |
| 2 | `list_dir` 自己目录，白名单为空 | 放行 |
| 3 | 读其它 Agent 目录内的文件，白名单为空 | 拒绝（`retryable=false`） |
| 4 | 经指向 `.agentos/skills/` 的软连接读 Skill 正文，白名单配 `<进程工作目录>/.agentos/skills/**` | 放行（按真实路径命中白名单） |
| 5 | 同场景，白名单不配 `<进程工作目录>/.agentos/skills/**` | 拒绝（软连接目标不被隐式规则放行） |
| 6 | 请求含 `..`，规范路径落在自己目录之外 | 拒绝 |
| 7 | 请求含 `..`，规范路径仍在自己目录之内（如 `<自己目录>/sub/../REFERENCE.md`） | 放行（与 6 对偶：判定基准是规范路径） |
| 8 | `ProfileContext` 为空 | 回退白名单（命中白名单即过、未命中即拒） |
| 9 | 自己目录已删除 | 回退白名单（拒绝） |
| 10 | 写自己目录内的文件，白名单为空 | 拒绝（只读裁决） |
| 11 | Agent 目录本身是软连接：读目标目录内的文件，白名单为空 | 拒绝（隐式放行不适用，回退空白名单） |
| 12 | Agent 目录本身是软连接：读目标目录内的文件，白名单显式放行目标目录 | 放行（隐式放行不适用，回退白名单命中放行） |
| 13 | 读自己目录内以 `.` 开头的文件（如 `.env`），白名单为空 | 放行（dotfile 排除不适用于本规则） |
| 14 | 请求路径为相对路径（如 `data/x.txt`） | 匹配期第 ④ 条拒绝（隐式放行不改变该结果，验证判定顺序） |
| 15 | 前缀比较单元测试：构造仅大小写不同的段序列 | 比较行为随平台规则（Linux 敏感、Windows 与 macOS 不敏感），且不依赖 `toRealPath()` 归一 |

**`checkHttpUrl` 的两步**

```text
① 动作形状
   - args 非空、args[0] 非空且匹配 RFC 7230 token 字符集（^[!#$%&'*+\-.^_`|~0-9A-Za-z]+$）；否则按未知动作默认拒绝
   - 方法比较大小写敏感：与 GET 精确相等才视为 GET，get 一类取值按非 GET 处理
     （须命中白名单；不归一化——避免「校验按 GET 豁免、线路发 get」的两侧不一致）
   - target.kind 必须是 NAMED 或 IP_LITERAL；INVALID / NOT_APPLICABLE 拒绝

② 域名白名单
   - target.kind == IP_LITERAL → 放行（已接受取舍）
   - target.kind == NAMED 且方法为 GET → 放行（GET 豁免）
   - target.kind == NAMED 且方法非 GET → target.domain 必须命中
     agentos.sandbox.http.allowed-domains，含裸 *；未命中 → 拒绝
```

两条口径：①「跳过域名白名单」只适用于 GET，不适用于「跳过校验」——除 `TargetParser` 判定 `INVALID` 的短路外，`check` 始终被调用；GET 只做动作形状校验、域名白名单对 GET 跳过，非 GET 与通知在目标为 `NAMED` 时才校验域名白名单；②`TargetParser` 的 `INVALID` 在 `check` 前短路，由 `ToolExecutor` 按确定性失败处理（`retryable=false`）——该路径 `check` 未被调用、不走 `check` 的异常出口；DNS 解析失败与连接超时在执行层按瞬态失败返回（`retryable=true`），不记作白名单拒绝。

> **取舍说明：** GET 豁免是对「最小权限、默认收紧」的有意偏离——`NAMED` + GET 不查域名白名单，GET 除动作形状外无附加运行时校验（无 IP 闸、无请求头检查），SSRF 防护完全依赖部署前提（受控网段、企业网络策略/防火墙）。请求 URL 与查询串的审计脱敏规则见本节审计入参脱敏段——审计**不构成数据外带的可观测边界**。该偏离属**已接受的取舍**，其风险属已接受风险，不是实现偏差；DemandAnalysis.md - `8.5 安全` 与 IndustryResearch.md - `5.6 AgentOS 在安全上怎么不重蹈 OpenClaw 的覆辙` 按同一口径写明。

**裁决记录。** 本节现行规则的历次评审裁决按日期登记如下；每条附一句收窄理由，理由以独立文字写在本节，不依赖外部文档。

- 设计评审 P21 决议 2026-11-02：核心阶段 `checkHttpUrl` 的运行时校验只保留动作形状与域名白名单，删除私网地址闸、HTTP 请求头黑名单与「不跟随重定向」三类控制。理由：应用层白名单是劝阻级防线、防的是模型误操作；IP 级与报文框架级控制在核心阶段交给部署网段的网络策略与所用 HTTP 客户端。
- 设计裁决 2026-11-02：重定向跟随移出 `checkHttpUrl` 与 `checkNotifyUrl`，由 HTTP 执行器与通知适配器承载。理由：`SandboxCheck` 是纯校验接口，执行行为留在校验里会让校验产生网络 IO、无法在无网络环境单测，也与「校验与执行分离」的定位冲突。同日决议 `SandboxAction` 不携带 `domain` 字段、URL 解析的派生结果放 `ParsedTarget`。理由：`SandboxAction` 由各 Tool 在申报阶段构造，派生结果只能在申报之后由 `ToolExecutor` 产生，塞进 record 会形成「先构造、后回填」的两阶段对象。同日决议重定向链经 `ToolResult.metadata` 承载。理由：`result_json` 是 `ToolResult` 的序列化结果，加 metadata 比旁路拼 JSON 更干净，也给后续审计元数据留扩展位。同日决议 `agentos.sandbox.http.max-redirect` 取 `0` 表示不跟随重定向。理由：`0` 本身就是「全部拒绝」的合法取值，不必另设开关。同日决议 notify 发送复用 Tool 档预算（`agentos.timeout.tool`，取当前调用生效值）。理由：notify 是工具调用，与 `http_post` 同一预算口径，不另开一档。
- 设计评审 P22 决议 2026-11-02：`checkNotifyUrl` 同源简化，只保留动作形状与通知域名白名单，通知渠道注册期只校验协议与域名白名单。理由：通知与 HTTP 共用同一套域名判定，两套规则会漂移；通知渠道地址含 token，仍由独立白名单管理。
- 设计裁决 2026-11-03：`http_post` 与 notify 的 3xx 跟随策略定稿——307/308 保留方法与正文、303 改用 GET 跟随并取结果页、301/302 按确定性失败。理由：提交类请求的正文必须送达或以可见失败结束；静默丢正文是假成功，自动重发 POST 又可能重复提交。同日决议非规范数字 IP（如 `2130706433`）保持 `NAMED`、必须命中白名单。理由：`IP_LITERAL` 跳过白名单，把非规范写法识别成 IP 会扩大放行面。同日决议 notify `content` 的审计脱敏由扩展阶段的审计增强统一设计；在此之前 `content` 明文进入 `tool_invocations.input_json` 是显式已接受的风险，本设计不新增独立的脱敏规则。理由：审计脱敏是一项独立能力，混入本批会扩大校验面收窄的改动范围；`content` 的脱敏范围取决于审计消费方，需与审计查询接口一并设计。
- 设计裁决 2026-11-04：userinfo 判据改为取原始授权串（`getRawAuthority()`）含 `@`；重定向目标不查 userinfo、只拦首跳；重定向集合收敛为 `{301, 302, 303, 307, 308}`；`12.1 Demo 一：每日天气（光杆 AGENT.md）` 与 `12.2 Demo 二：每日科技日报（AGENT.md + 公共 Skill 绑定）` 两张 Demo 前置条件表顺序重排。理由：JDK 21.0.10 实测 `getUserInfo()` 在 host 解析失败时返回 `null`，按它判定会放行带凭证的类 IP 串；重定向目标由服务端给出，是否发送 userinfo 取决于所用 HTTP 客户端，审计链已抹掉 userinfo；非标准 3xx 没有重定向语义，收敛集合避免把缓存命中误判为跳转；前置表原顺序会导致 Agent 不注册或渠道注册被拒。
- 设计裁决 2026-11-05：集合外 3xx（`300` / `304` / `305` / `306`）按收到该 3xx 的请求方法分流——请求方法为 GET 时按最终响应返回，为非 GET 时确定性失败并报「服务端未处理提交」。理由：条件 GET 命中缓存属于读取成功；提交类请求收到这类响应说明正文未被处理，报成功即假成功。
- 用户裁决 2026-11-14：工具入参中的自由文本正文明文落库属已接受风险、按类覆盖——`notify.content`、`http_post.body`、`write_file.content`、`save_memory.content` 四类内置字段作举例，MCP 工具与 `@Tool` Bean 工具的入参同样整包进入 `tool_invocations.input_json`、同属已接受风险；权威处为本节审计入参脱敏段。理由：与设计裁决 2026-11-03 的 `content` 条同源——审计脱敏是一项独立能力，范围取决于审计消费方，需与查询接口一并设计；按类覆盖是该设计的输入，不是它的替代。
- 用户裁决 2026-11-15：审计地址三处（`ParsedTarget.redacted`、`RedirectHop.url`、`RedirectResult.failureLocation`）保留端口；首跳解析失败时 `input_json` 记入参原文。理由：含端口让审计能区分同主机不同端口；记原文让失败调用在审计里留得下地址，代价是解析失败的地址可能带凭证落库、暴露面等于数据库访问面。

**域名白名单匹配（`agentos.sandbox.http.allowed-domains` 与 `agentos.sandbox.notify.allowed-domains`）**

每一项取三种形态之一：

| 形态 | 语义 | 匹配 | 不匹配 |
|---|---|---|---|
| `*` | 全部域名 | 任意 host | — |
| `*.example.com` | 标签边界后缀 | `example.com`、`a.example.com`、`a.b.example.com` | `evilgoogle.com`、`google.com.cn` |
| `api.example.com` | 精确 host | 仅该 host | `a.api.example.com` |

白名单按 `ParsedTarget.domain` 判定（由原始 host 归一化）；`IP_LITERAL` 已在 check 内跳过白名单，不再有 IP 字面量匹配规则。归一化由匹配器对 `target.domain` 做防御式归一，规则与 `TargetParser` 同源（去端口已在解析期完成），不在此重复抄写归一化步骤。`*.example.com` 包含 Apex 域 `example.com` 本身。`agentos.sandbox.notify.allowed-domains` 允许裸 `*`，但配置为 `*` 时启动日志打 `WARN`，并在文档中写明「配 `*` 等于关闭该白名单」。核心阶段只校验请求 URL 本身的域名、不约束连接侧的再次解析（移除项清单见 `6.7 Sandbox 检查` 的 (4) 扩展阶段按信号驱动升级，部署前提与已接受取舍见 `6.7 Sandbox 检查` 的 (2) `SandboxChecker` 的取舍说明）。

**能力边界。** 请求头不做策略校验；`Authorization` / `Cookie` 可用；需要凭证的调用直接由 Tool 自身管理，审计不落头值。

任意校验失败抛 `SandboxViolationException`，本次 Tool 调用终止、循环继续：ToolExecutor 捕获后以失败结果回喂模型（`ToolResult.success=false`、`retryable=false`）——白名单拒绝不会因重试而消失：它取决于管理员侧配置（四张白名单在 application.yaml、改配置需重启；通知渠道 URL 由注册表运行时解析、注册表可经 API 修改），重试本身不改变任何前提。标志只表达"重试不改变结果"，不限制模型换参数或换工具再次调用（与校验①及 `6.4 Plugin Tool 方式二：自己写 MCP server` 的"坏参数 → 不可重试"同口径）。不触发 `4.3 关键设计点`，ReAct 迭代计数照常。异常信息复用既有失败审计路径写入 `tool_invocations`（`success=false`、`error_message`），不需要为 Sandbox 单独新增审计逻辑。

> **异常 message 脱敏：** `SandboxViolationException` 的 message 只含动作类型与目标域名（或路径），不回显头值——`authorization` 与 `cookie` 的值属凭证，按密钥红线（日志与命令行最多 5 位前缀，见 `8.8 配置与密钥加载`）同口径脱敏；message 一律不含完整 URL——NOTIFY/HTTP 的 URL 内含等同凭证的 token（见 ``6.8 通知推送（`NotifyTools`）``），message 会经 `error_message` 落审计表。实现上收一个统一的拒绝出口（如私有 `reject(actionType, host)`），四个 check 方法拒绝时都走它，脱敏纪律收在一处。

> **重试标记归属：** `SandboxViolationException` 不携带重试标记（只承载 message，不含原始 `cause`，不新增其他结构化字段），`ToolExecutor` 捕获后的处置见本节执行入口段；申报期渠道解析失败是另一类出口，`NotifyChannelResolveException` 携带 `retryable`（见 ``6.8 通知推送（`NotifyTools`）`` 的 ``(4) `NotifyTools` 内置 Tool``）；两者不合并。是否携带按抛出方有无瞬态判断依据定：校验异常的抛出方只看静态白名单配置、重试不改变结果，由捕获方定值；渠道解析要看注册表可达性，注册表可达性属瞬态，由抛出方带标记。

> **审计入参脱敏：** 请求 URL 进入 `tool_invocations.input_json` 前保留协议、主机、路径，抹掉 userinfo 与查询串；请求头值同样不落原文。新增配置键 `agentos.audit.url-redaction`（布尔，缺省 `true`）供排障关闭；`agentos.audit.url-redaction` 只决定 `input_json` 里请求 URL 记 `raw` 还是 `redacted`（开启记 `redacted`，关闭记 `raw`）；`RedirectHop.url` 与 `failureLocation` 恒为脱敏形态，不随该开关变化。关闭时启动日志打 `WARN`，并写明「关闭后 `input_json` 保存完整 URL，仅限排障期使用」。主机在此指授权串中的主机部分，含端口——它同时约束 `redacted`、`RedirectHop.url`、`failureLocation` 三处，三处都与 `ParsedTarget.host` 分开解释——后者是排障日志字段、不进入审计（见 `ParsedTarget` 字段表的「`host`」行）。凭证若在 `path` 段（如飞书群机器人的 webhook 地址形如 `.../hook/<token>`），脱敏后的重定向链仍含该段、随链经 `result_json` 落库；`failureLocation` 经 `error_message` 落库，两处仍含该段同属已接受风险。该开关只决定 `input_json` 里请求 URL 记 `raw` 还是 `redacted`（开启记 `redacted`，关闭记 `raw`），只适用于解析成功、带 URL 的 `HTTP_REQUEST` 调用；NOTIFY 的 `input_json` 只记 `{content, channel}`，不含 URL，因此该开关在 NOTIFY 调用上没有可切换的对象。因此同一次调用的审计记录里可以并存两种 URL 形态——`input_json` 的那一份随开关，重定向链的那一份恒脱敏；链经 `ToolResult.metadata.redirectChain` 序列化进 `result_json`，`failureLocation` 不是 `ToolResult` 的字段、只经 `ToolResult.errorMessage` 落 `error_message` 列，不进 `result_json`。首跳解析失败的调用不走本段：`INVALID` 态 `raw` 与 `redacted` 皆为空串，开关没有可切换的对象，按下一段记入参原文。

> **首跳解析失败记入参原文（2026-11-15 用户裁决）：** 首跳解析失败（`INVALID`）时，`tool_invocations.input_json` 的请求 URL 记入参 JSON 里模型给的 URL 原文；字段名是 `url`（`http_get` 与 `http_post` 的入参都是 `url`，见 `6.2 内置 Tool（九个）` 的「内置 Tool 入参表（九个）」的「`http_get`」行与「`http_post`」行）。本口径只适用于 URL 由模型在入参 JSON 里给出的调用；`notify` 的 URL 来自渠道注册表、入参 JSON 不含 URL，首跳解析失败时 `input_json` 仍只记 `{content, channel}`、不为它补 URL。**来源**：取自入参 JSON（模型给的 `url` 字符串），不取 `ParsedTarget.raw`——后者在 `INVALID` 态仍为空串，`ParsedTarget.raw` 在 `INVALID` 态为空串的口径不变；两个来源不得混成一个：`raw` 只交发请求方，审计取原文走参数字符串。**定性**：属按类覆盖的自由文本正文明文落库已接受风险的延伸，理由同源：脱敏是一项独立能力，范围取决于审计消费方，需与查询接口一并设计，不写成新的独立风险条目。**后果**：解析失败的地址可能含凭证，会以原文进入 `tool_invocations`；核心阶段无审计查询端点，但排障与验收直接读库，暴露面等于数据库访问面。该开关在该路径不适用。

> **自由文本正文属显式已接受风险（按类覆盖）：** 工具入参中的自由文本正文明文落库属已接受风险——落库形态是整包进入 `tool_invocations.input_json`；四类内置字段作举例：`notify.content`、`http_post.body`、`write_file.content`、`save_memory.content`。覆盖范围按类、不按项：MCP 工具与 `@Tool` Bean 工具的入参同样整包进入，同属已接受风险。措辞限定在审计面——审计写入在 `ToolExecutor`，三路无差别；白名单的「只覆盖内置 Tool」是另一件事（见 `6.7 Sandbox 检查` 的 `(3) 校验挂载点（单一咽喉）`）。内容随审计表保留，保留期与审计表相同；核心阶段无审计查询端点，排障与验收直接读库，暴露面等于数据库访问面。

> **键边界：** 上述配置键只管 URL；非 URL 入参内容将来若要脱敏，另设键或并入扩展阶段的审计增强。2026-11-03 的「由扩展阶段的审计增强统一设计」承诺继续有效，按类覆盖是该设计的输入，不是它的替代。

**四张白名单的统一写法与匹配规则**

四张白名单统一使用 YAML 列表，不使用分隔符字符串（Linux 文件名可含 `;`，用 `;` 会把合法路径切坏）。列表项处理：首尾去空白、拒绝空条目、重复条目去重。

```yaml
agentos:
  sandbox:
    file:
      allowed-paths:
        - /data/**
        - /logs/*.log
    shell:
      allowed-commands:
        - /usr/bin/python3
    http:
      allowed-domains:
        - api.open-meteo.com
        - "*.internal.example.com"
      max-redirect: 5
    notify:
      allowed-domains:
        - open.feishu.cn
```

| 白名单 | 匹配方式 | 通配符 | 裸 `*` | 归一化 |
|---|---|---|---|---|
| `agentos.sandbox.file.allowed-paths` | glob：`*` 单段、`**` 跨段 | 支持 `*` / `**` | 拒绝「仅根 + 通配」 | `toRealPath()`；大小写按平台 |
| `agentos.sandbox.shell.allowed-commands` | 精确匹配绝对路径 | 不支持 | 无意义 | `toRealPath()` |
| `agentos.sandbox.http.allowed-domains` | 标签边界后缀 | `*.example.com` / `*` | 允许 | 小写、去尾点、去端口 |
| `agentos.sandbox.notify.allowed-domains` | 同 `agentos.sandbox.http.allowed-domains` | 同上 | 允许 + 启动 `WARN` | 同上 |

#### (3) 校验挂载点（单一咽喉）

`ToolExecutor` 在执行入口按固定次序过两道校验，其中 ① schema 之后、② 白名单之前，仅对 `HTTP_REQUEST` / `NOTIFY` 调 `parse(target, null)` 解析动作的 `target`，其余动作由 `ToolExecutor` 取 `notApplicable()`。① 入参 JSON Schema 校验：按 `getInputSchema()` 做基础关键词检查（type / required / enum / properties / items，对应六项：JSON 可解析、根类型为对象、必填字段存在、字段类型匹配、取值在枚举内、无未知字段）；pattern / format 等高级关键词声明了也跳过、不报错（内置手写 schema 不使用高级关键词；MCP server 若声明，核心阶段不保证执行其约束）。三路全覆盖、无豁免；失败 = 不可重试失败结果回喂模型（`ToolResult.success=false, retryable=false`）并照常落审计，不触发 `4.3 关键设计点`、ReAct 迭代计数照常；错误信息含工具名、字段名与原因、不含字段实际值。未知字段拒绝的连带效应：内置手写 schema 漏声明可选参数从"静默漂移"变"显式误拒"（错误信息点名漏声明字段，修复方向=补声明）；MCP server 自报 schema 不规范导致的误拒同理模型可自纠，反复误拒的治理动作是管理员在 `mcp-servers.yaml` 下线/更换该 server（设计评审 Q3 决议，2026-09-23）。② 白名单：统一调用 `sandbox.check(...)`，动作清单来自各 Tool 的 `sandboxActions(inputJson)` 申报（见 `6.1 AgentOSTool 抽象`；入参形状由 ① 保证；notify 渠道解析失败在申报阶段处理、不构造 action——渠道不存在按确定性失败（`retryable=false`），注册表不可读按瞬态失败（`retryable=true`），解析时点与失败路径见 ``6.8 通知推送（`NotifyTools`）`` 的渠道解析说明）——`FileTools`、`ShellTools`、`HttpTools`、`NotifyTools`（经 `WebhookNotifyAdapter`，NOTIFY 动作）只负责申报动作，不在自己 `execute` 里自行调用；校验通过才执行真正的 IO（设计评审 Q5① 决议，2026-09-14）：

> **校验挂载次序与两类失败：** 次序为入参 schema 校验 → 申报（`sandboxActions`）→ 仅 URL 类动作经 `TargetParser` 解析（在申报之后、`check` 之外）；文件 / Shell 动作由 `ToolExecutor` 取 `ParsedTarget.notApplicable()` → 白名单校验「动作形状 / 域名白名单（`target.kind == NAMED` 且非 GET 才校验，GET 豁免；`NOTIFY` 在 `target.kind == NAMED` 时校验通知白名单，目标为 IP 字面量时放行）」→ 执行（重定向由执行层显式循环跟随，见 `6.2 内置 Tool（九个）`）；两类失败：`TargetParser` 的 `INVALID` 与策略拒绝是确定性失败（`retryable=false`），DNS / 网络失败是瞬态失败（`retryable=true`；已发生 303 后按确定性处理，`retryable=false`）。

> **未知动作默认拒绝：** `SandboxChecker` 对未知 ActionType 一律默认拒绝——白名单类安全机制的失败方向必须是"拦下"而非"放行"；误拦可修白名单纠正，漏拦是安全事故（设计评审 Q5② 决议，2026-09-14）。

> **覆盖边界（只覆盖内置 Tool）：** Sandbox 校验不覆盖 Plugin Tool——MCP 工具（方式二）与 `@Tool` Bean 工具（方式三）均不经过 `SandboxCheck.check`。依据：MCP server 由管理员在 `mcp-servers.yaml` 配置，属信任边界外的可信组件；方式三 Bean 是与 AgentOS 同进程运行的业务方自写代码，同一信任级。应用层白名单防的是模型犯傻误操作、不是全量 Tool 治理，Profile `tools` 子集与扩展阶段 Tool Policy 承担其余治理（见本节要点二）。该豁免仅指白名单这一道关；入参 schema 校验是契约校验（参数是否按说明书传），三路全覆盖、无豁免（设计评审 Q3 决议，2026-09-23）。

**「单一咽喉」的口径。** 「校验在执行入口统一调用一次」（见 `4.2 模块组成`）说的是 Tool 执行路径；管理面注册校验复用同一 `SandboxChecker` 实现、同一 `TargetParser` 与同一套规则，不构成第二套逻辑。

MemoryTools（`save_memory` / `recall_memory`）申报**空清单**：两者经 `LongTermMemoryStore` 存取，存储位置由底座按当前 `<Agent, 用户>` 身份派生（`.agentos/memory/<agent>/<user>/MEMORY.md`，见 `5.1 模块组成`），模型入参为 `content`/`scope`（save_memory）与检索关键词（recall_memory），均不含模型可控的路径或地址——无涉外动作可申报（ActionType 也无记忆类取值）。不申报 `FILE_WRITE` 的原因：那会把记忆可用性耦合进 `agentos.sandbox.file.allowed-paths` 配置（白名单未配记忆目录即存记忆失败），且 SQLite/Mem0 档不落文件、申报随后端漂移——空清单是三档后端统一的唯一答案。内置空清单的语义是"无涉外动作可申报"，与覆盖边界中 MCP/@Tool 的"豁免"不同源：前者在治理边界内、只是没有可拦的输入，后者在治理边界外。失败与审计照常：调用落 `tool_invocations`，失败分类随 `4.2 模块组成` 的可重试统一口径（如记忆档目录不可写＝确定性失败、不可重试）。配套防回归测试断言九个内置工具的 sandboxActions 申报与本节枚举一致（四组对样本入参返回对应动作类型、MemoryTools 恒返回空清单）；落位见各阶段实施计划。（设计评审 Q5 裁决，2026-09-24）

**注册期校验挂载点。** `POST` / `PUT /api/v1/notify-channels` 写入前先经 `TargetParser` 解析（协议非法即 `INVALID` 短路），再对有效解析结果调 `SandboxCheck` 校验通知白名单（见 ``6.8 通知推送（`NotifyTools`）``）。

![Sandbox 校验流程：ToolExecutor 在执行入口统一调用 SandboxCheck.check(action, target)（动作清单由各 Tool 经 sandboxActions 申报；URL 类动作的 target 由 TargetParser 解析，文件 / Shell 动作由 ToolExecutor 取 notApplicable()），通过则继续执行、重定向由执行层显式循环跟随，拒绝则抛异常并走既有审计路径](imgs/docs-sandbox-flow.svg)

*图注：五组内置工具中四组申报涉外动作、受白名单校验；MemoryTools 申报空清单——无涉外动作可申报、非豁免（见上）。*

#### (4) 扩展阶段按信号驱动升级

接口不变，只新增实现类：

| 阶段 | 实现 | 升级信号 |
| ------ | ------ | ------ |
| 核心阶段 | `SandboxChecker`（应用层 Path/Pattern 白名单） | — |
| 扩展阶段一 | 容器隔离（namespace + cgroups + seccomp），经 `execute_code` Runner（新接口）承载，`SandboxCheck.check` 继续作为前置校验保留 | 要跑相对不可信代码，或要做多租户 |
| 扩展阶段二 | microVM（Firecracker / Kata / gVisor），经 `execute_code` Runner（新接口）承载，`SandboxCheck.check` 继续作为前置校验保留 | 要跑完全不可信代码，或要规模化多租户 |

> **要点一：** 应用层白名单是"劝阻级"防线，防的是模型犯傻误操作，防不住蓄意绕过，核心阶段不建议用它跑完全不可信的代码或对外做多租户。核心阶段出站请求的运行时校验只剩动作形状与域名白名单（文件路径与 Shell 命令白名单不变），IP 级、请求头、逐跳检查已移除（移除项清单见下）；部署前提与已接受风险见 `6.7 Sandbox 检查` 的 (2) `SandboxChecker` 的取舍说明。
>
> **核心阶段移除项（扩展阶段按需求与调研重新设计；不排期，但必须留档）：**
>
> 1. 私网地址闸（含私网 host 白名单例外）。
> 2. HTTP 请求头黑名单与 4 条结构约束。
> 3. 重定向逐跳域名检查。
> 4. IP 形式 target 的域名/地址校验。
> 5. DNS 重绑定与解析地址复检。
> 6. 重定向目标的 userinfo 检查（设计裁决 2026-11-04：核心阶段不做）。
>
> **要点二：** Sandbox 加白名单是核心阶段唯一的 Tool 治理手段，而 Profile 级的 Tool Policy（哪个 Agent 能用哪些 Tool）放在扩展阶段。核心阶段 Profile 的 `tools` 字段已经能限定 Agent 可用 Tool 子集（限定范围只含内置与方式三裸名；MCP 工具由 `mcp-servers` 字段按 server 整组引入，server 内的工具粒度收窄归扩展阶段，见 `6.6 ToolRegistry`），算是 Tool 治理的雏形，完整的 allow/deny 策略扩展阶段补。

### 6.8 通知推送（`NotifyTools`）

一句话：**入站有 Channel Adapter 负责"消息怎么进来"，出站现在缺一个对称的东西负责"消息怎么出去"——`NotifyTools` 补的就是这一块。**

在两个验收 Demo 出现之前，AgentOS 没有真正需要"主动往外推一条消息"这件事——CLI 和 Web Service 都是别人发消息进来、Agent 回一句话，回复方式是同步返回，不需要额外的推送机制。但"每日天气""每日科技日报"这类定时触发的 Demo 不一样：`AgentScheduler` 到点自动跑，没有人在等着看响应，Agent 必须**主动**把结果送到人能看到的地方（企业 IM 群），这就需要一个"往外推"的能力。

#### (1) 没有这个模块会怎样

每个业务方定义 Agent 时都要自己在 Skill 里手写"调 `http_post` 打这个 webhook URL"，或者自己去找一个企业微信/飞书的 MCP server 配上——每个 Skill 各写一份，重复且不统一，跟前面 Sandbox、Memory 强调的"接口先行"原则相反。

#### (2) `NotifyChannelAdapter` 接口

跟 `6.7 Sandbox 检查` 同样的思路：先定一个不携带具体渠道细节的抽象接口，表达"把一条内容送到某个通知目标"这个意图：

```text
NotifySendResult send(NotifyTarget target, String content)

NotifyTarget = { channelType: String, config: Map<String, String> }

NotifySendResult = {
  success: boolean,                  // 成功标识
  errorMessage: String,              // 错误信息；成功为 null
  content: String,                   // 回给模型的文本，进 ToolResult.content；失败为 null
  redirectChain: List,               // 重定向链，逐跳 url / status / method（与 metadata.redirectChain 同构）
  postRedirectedToResult: boolean,   // 仅在非 GET 推送请求后跟 303 时为 true
  finalStatus: int,                  // 最终响应状态码；RedirectResult.outcome != SUCCESS 时置 0（哨兵值，NotifyTools 据此判断是否写 metadata.finalStatus）
  retryable: boolean                 // 失败时按成因给出（瞬态 true / 确定性 false；已发生 303 后一律 false）；成功时 false、不使用；进 ToolResult.retryable
}

构造规则（由 WebhookNotifyAdapter 从 HttpRedirectExecutor 返回的 RedirectResult 构造）：outcome == SUCCESS 时写入 finalStatus，outcome != SUCCESS 时 finalStatus 置 0；retryable 按 outcome 与传输层失败成因映射（`TRANSPORT_FAILURE` / `DEADLINE_EXCEEDED` 且未发生 303 → true；已发生 303 或其余失败 → false；成功 → false）。
```

`RedirectResult` 与 `RedirectHop` 的字段定义见 `6.2 内置 Tool（九个）` 的执行层类型定义段。

#### (3) `WebhookNotifyAdapter`（核心阶段唯一实现）

用通用 HTTP webhook 承接所有场景——企业微信、飞书、钉钉的群机器人都提供 webhook 地址，核心阶段不用逐家接它们的专用 API（签名算法、AccessToken 刷新这些认证细节核心阶段不做），按 `NotifyTarget.channelType` 选择报文模板，把 `content` 包成对应 JSON，经 `HttpRedirectExecutor` 显式循环跟随发送，最多 `agentos.sandbox.http.max-redirect` 跳（`0` = 不跟随；与 `http_get` / `http_post` 共用同一配置）。执行器级规则与 `http_post` 相同（关闭客户端自动跟随、`NO_LOCATION` 确定性失败、超限链保留、传输层失败以 `TRANSPORT_FAILURE` 返回并保留已发生的跳与 303 标记）。最终正文进 `content`，最终 URL 不进入模型侧内容；审计侧不设单独的最终 URL 字段——重定向循环正常结束（`outcome == SUCCESS`）且 `redirectChain` 非空（发生过集合内重定向）时，最终 URL 以 `redirectChain` 末项的脱敏 `url` 落审计；`outcome != SUCCESS` 的调用一律不套用该句（含未跟随 3xx 即失败的 `SCHEME_NOT_ALLOWED` / `NON_REDIRECT_3XX` / `REDIRECT_METHOD_NOT_PRESERVED` / `NO_LOCATION`）：`finalStatus` 为 0、`finalBody` 无意义，`redirectChain` 即使非空（超限保留触发超限、未被请求的这一跳、`DEADLINE_EXCEEDED` / `TRANSPORT_FAILURE` 保留已发生的跳、303 后失败保留 303 与后续跳）也不记最终 URL；无集合内重定向的调用（无论成功失败）`redirectChain` 键省略，不另记——`HTTP_REQUEST` 的请求 URL 另见 `input_json`（脱敏口径见 `6.7 Sandbox 检查` 的审计入参脱敏段），NOTIFY 的 `input_json` 不含 URL。重定向口径与 `http_post` 一致（设计裁决 2026-11-03：notify 的重定向跟随按 `http_post` 口径收紧，不「跟随全部」；方法限定同 `http_post`——`PRG_AWARE` 仅当当前请求方法为非 GET，303 之后的结果页 GET 按集合内 3xx 的 GET 规则跟随）：307/308 保留方法与正文、重发 POST；303 跟随为 GET，结果页正文进 `NotifySendResult.content`、标记 `postRedirectedToResult=true`；301/302 不跟随、确定性失败，错误信息含状态码与「消息可能已处理，不要直接重试」；`failureLocation` 非空时另含 `Location`（脱敏），为空时统一写固定短语「无可用的 `Location`」（成因区分只进 DEBUG 日志）。303 的结果页 GET 失败时 `success=false`，错误信息写「消息可能已处理；结果页获取失败；不要直接重试」，`redirectChain` 保留 303 与后续跳。最终响应为 4xx / 5xx 时 `NotifySendResult.success=false`（服务端业务错口径）；重定向循环共享当前调用生效的 Tool 档预算，循环总 deadline 超过按瞬态失败（`retryable=true`）返回；已发生 303 后任何失败一律 `retryable=false`（错误信息「消息可能已处理；结果页获取失败；不要直接重试」）。集合外 3xx（`300` / `304` / `305` / `306`）按收到该状态码的请求方法分流（设计裁决 2026-11-05）：推送请求（POST）按确定性失败，错误信息「服务端未处理提交（状态码 N），不要直接重试」；303 之后的结果页 GET 收到集合外 3xx 按最终响应返回（`success=true`），状态码经 `NotifySendResult.finalStatus` 进 `metadata.finalStatus`。NOTIFY 动作由 `NotifyTools` 经 `sandboxActions` 申报、ToolExecutor 在执行入口统一校验（见 `6.7 Sandbox 检查`），适配器只负责发送；校验独立的 `agentos.sandbox.notify.allowed-domains` 白名单——通知渠道域名（webhook URL 内含 token 等同凭证）不进入通用 HTTP 白名单，`http_post` 打不到它们。

| `channelType` | 含义 | 报文形状 |
|---|---|---|
| `lark` | 飞书群机器人 | `{"msg_type":"text","content":{"text":"<content>"}}` |
| `wecom` | 企业微信群机器人 | `{"msgtype":"text","text":{"content":"<content>"}}` |
| `dingtalk` | 钉钉群机器人 | `{"msgtype":"text","text":{"content":"<content>"}}` |
| `webhook` | 通用 webhook | `{"content":"<content>"}` |

类名为历史命名（`WebhookNotifyAdapter`），实际按渠道类型分派四种模板；实现期如需更名，须同步 `10. 项目工程结构`（`agentos-tool` 行）（不强制更名）。

**`NotifySendResult.content` 的取值（设计裁决 2026-11-04）。** 普通成功 → 固定成功文案（内容实施期定稿；只要求对模型可读、不含渠道 URL 与凭证）；303 结果页成功 → `RedirectResult.finalBody`，为空时退回固定成功文案；失败 → `null`（原因由错误信息承载）。注意与入参区分：`NotifySendResult.content` 是回给模型的文本（对应 `ToolResult.content`），与 `notify` 入参的 `content`（要推送的消息正文）不是同一个值，两者不得互相赋值。

#### (4) `NotifyTools` 内置 Tool

归 `agentos-tool`，走五方法接口注册（见 `6.1 AgentOSTool 抽象`）：

```text
notify(content: String, channel: String)
```

`channel` 参数（必填）是通知渠道的全局注册名。通知渠道通过 `/api/v1/notify-channels` 做 CRUD（核心阶段经 API/Swagger 操作；管理台页面放扩展阶段，下同），持久化在 SQLite 的 `notify_channels` 表；每项包含 `name`、`type`、`url` 和可选的 `description`；`type` 取 `lark` / `wecom` / `dingtalk` / `webhook` 四值之一，决定 `WebhookNotifyAdapter` 的报文模板。Agent 在 `AGENT.md` 正文中用自然语言按名引用渠道，LLM 调用时传 `channel` 和 `content`，`NotifyTools` 再经 core 的 `NotifyChannelStore` 接口从注册表解析适配器和 URL（web 侧 `NotifyChannelApiController` 消费同一接口；删除渠道不做引用检查的 M2 口径不变）。渠道解析分申报期与执行期两次，各按 `channel` 名查一次注册表；执行期不复用申报期结果、不与申报期目标比对、也不在 `execute` 内再次校验；申报期解析失败在 check 之前短路、不构造 action、不调用 check——出口机制：解析失败由 `NotifyTools` 在申报阶段抛出携带 retryable 标记的运行时异常（渠道不存在＝确定性失败 `retryable=false`，注册表不可读 / IO 失败＝瞬态失败 `retryable=true`），`ToolExecutor` 在调用 check 之前捕获、按标记构造失败结果回喂，不进入白名单校验（`NotifyChannelResolveException`，归 `agentos-core`）。异常带不带 `retryable`，按抛出方有无瞬态依据定：注册表不可读属瞬态、渠道不存在属确定性。申报期由 `sandboxActions` 把空映射成 `retryable=false`、把异常包成携带 `retryable=true` 的 `NotifyChannelResolveException`（该类只在这里抛）；执行期由 `execute` 把空映射成 `retryable=false`、把异常映射成 `retryable=true`，直接返回失败 `ToolResult`、不抛该异常。执行期两个成因与取值：渠道不存在 → `retryable=false`，注册表不可读 → `retryable=true`；失败由 `NotifyTools.execute` 返回失败 `ToolResult`、`ToolExecutor` 不参与。`URL₂` 可能与 `URL₁` 不同属已接受取舍：`URL₂` 要么就是已过注册期白名单的 `URL₁`，要么来自一次同样通过注册期校验的更新；存量渠道不回溯校验。审计口径不变，`input_json` 仍只记 `{content, channel}`；`input_json` 不含 URL，`URL₁` 不进审计，两者无从比对。申报期渠道解析以异常出口（而非像工具查找缺失那样返回空 `Optional`），差别在接口形状：`sandboxActions` 只能返回动作清单，没有位置表达失败态。渠道解析失败时不构造 `NotifySendResult`，直接构造失败 `ToolResult`。具体 webhook 地址不进入对话，增加或修改渠道也无需改 Agent；`AGENT.md` frontmatter 不包含 `notify_channels` 字段。删除渠道时核心阶段不做引用检查（M2，2026-09-26）：被 Agent 正文按名引用的渠道可被直接删除，之后 `notify` 调用报渠道不存在——确定性失败、不可重试（`4.2 模块组成` 口径）；引用检查随扩展阶段 Tool Policy 补。`notify` 的返回处理：`NotifyTools` 用 `NotifySendResult` 构造 `ToolResult`——`content` 进 `ToolResult.content`；`finalStatus` 在 `NotifySendResult.finalStatus != 0` 时写成 `metadata.finalStatus`、为 0 时不写该键；`retryable` 从 `NotifySendResult.retryable` 取、写入 `ToolResult.retryable`（已发生 303 后适配器必给 `false`）；`redirectChain` 与 `postRedirectedToResult` 进 `metadata`（进 `metadata` 前把链项转为 `Map<String, Object>`，键 `url` / `status` / `method`；`redirectChain` 仅在非空时写入该键，`postRedirectedToResult` 仅在发生 303 结果页跟随时写入）。注册期校验（设计评审 P22 决议 2026-11-02：注册时只校验协议与域名白名单）：`POST` / `PUT /api/v1/notify-channels` 写入前先经 `TargetParser` 解析（协议非法即 `INVALID` 短路）、再对有效解析结果过 `SandboxCheck` 校验通知白名单——`target.kind == IP_LITERAL` 放行（跳过白名单）；解析出 `INVALID` 或校验抛 `SandboxViolationException` 映射为 `INVALID_ARGUMENT`。

![NotifyTools 设计：接口先行，核心阶段只实现 WebhookNotifyAdapter，扩展阶段新增专用渠道 Adapter](imgs/docs-notify.svg)

**裁决记录。** 设计评审 P13 决议 2026-11-02：通知渠道注册期只校验协议与域名白名单——无认证的 notify-channels 注册可指向内网 webhook，风险已接受、不修。

**存量渠道的升级说明。** 注册期校验只对新注册与更新记录生效，存量渠道不回溯校验；`agentos.sandbox.notify.allowed-domains` 配空白名单时，存量渠道的运行时 `notify` 会因 `NAMED` 未命中白名单而确定性失败（`retryable=false`）。存量渠道若 URL 不可解析、协议不是 `http` / `https`、含 userinfo 或 host 为空，变更后运行时 `notify` 会按 `INVALID` 确定性失败（`retryable=false`）。上线前管理员须核对存量 `notify_channels.url` 与 `agentos.sandbox.notify.allowed-domains` 的一致性，并核对本段列出的 `INVALID` 情形。

#### (5) 跟已有机制的关系

- **审计：** `notify` 跟其他 Tool 一样走 `ToolExecutor` 现有的成功/失败审计路径，写入 `tool_invocations`，不新增审计逻辑。
- **Sandbox：** NOTIFY 动作经 NotifyTools 申报、进 ToolExecutor 统一校验（见 `6.7 Sandbox 检查`），通知域名独立白名单。
- **跟入站 Channel 的对称关系，但不是同一个东西：** `ChannelAdapter`（`8.4 Channel 接入`）解决"什么触发 Agent 开始跑"，`NotifyChannelAdapter` 解决"Agent 跑完把结果送到哪"——语义方向相反，所以分开建模，不合并成一个抽象；同一个企业微信群，可能同时是某个 Agent 的入站 Channel、又是另一个 Agent 的出站通知目标。
- **和 Plugin Tool 方式二（MCP）的边界：** 如果业务方需要企业微信官方富文本卡片消息这种更复杂的格式，`notify` 简单场景之外仍然可以走 MCP 方式二自己接一个专用 MCP server，两条路并存，`notify` 只是把"最常见的纯文本/webhook 推送"这个重复劳动统一掉，不是要吃掉 MCP 方式二的场景。

---

## 7. 核心能力五：Web Service

Web Service 是 AgentOS 的对外完整门面，业务系统通过 REST API 接入。前面四大能力是 AgentOS 的内部能力，Web Service 是对外暴露。没有 Web Service，AgentOS 只是一个 CLI 工具，无法跟企业现有业务系统集成。这也是 AgentOS 区别于偏个人定位的 OpenClaw、Hermes 的关键能力。

### 7.1 模块组成

#### (1) `WebServer` 模块

启动 Spring MVC 服务器，`agentos serve` 命令触发，默认端口 `8080`，开启 Java 21 virtual thread（`spring.threads.virtual.enabled=true`，Spring Boot 3.5.16 官方属性，第一天即启用；若实现期实测不可用，允许改用等效机制并回改本节——设计评审 Q1 决议，2026-09-14）。

#### (2) `ApiController` 集合

按资源分八个 Controller：`SessionApiController`（会话管理）、`AgentApiController`（无状态调用）、`ProfileApiController`（Profile 查询）、`MemoryApiController`（Memory 查询）、`ToolApiController`（Tool 信息）、`SystemApiController`（系统状态）、`NotifyChannelApiController`（通知渠道注册 CRUD）、`ScheduleApiController`（定时任务运行控制，见 `8.5 定时任务（第三种触发源）`；其中 `NotifyChannelApiController`/`ScheduleApiController` 随第四周收尾端点交付，见 `13. 实施节奏（4 周）`）。每个 Controller 只做参数校验、响应包装、错误处理，实际逻辑委托给核心层的服务；委托取数一律经 core 的服务或接口：`NotifyChannelApiController` 经 `NotifyChannelStore`、`MemoryApiController` 经 `LongTermMemoryView`（显式传 agent/user，api.md - `§3.1 基础 10 个（第三周交付）` #7）、`ToolApiController` 经 `ToolCatalog` 列表方法取数（同清单 #8；枚举到小写字符串（`builtin` / `bean` / `mcp`）的映射在该 Controller 的响应装配处完成，非 MCP 的 `sourceName` 由响应装配处把空 `Optional` 映射成 `null`、键不省略）、`ProfileApiController` 经 `ProfileRegistry` 的列表方法 `list()` 取数（同清单 #6；只含已注册的 Profile，数组顺序不约定；响应字段 `name` / `description` / `provider` / `model` 的映射在该 Controller 的响应装配处完成——`provider` 取 `provider.name`，`model` 取 `settings.model`、未声明时经 `ProviderCatalog` 取该 Provider 的缺省模型，未声明的可空字段为 null、键不省略，`agentos-core` 的 `Profile` 不挂 JSON 注解）、`SystemApiController` 经 `ProviderCatalog`（`GET /api/v1/info` 的 providers 段：响应键 `name` / `defaultModel` / `models` 的映射在该 Controller 的响应装配处完成，`agentos-core` 的类型不挂 JSON 注解，`providers` 数组顺序不约定；`version` 取自构建元数据——`agentos-boot` 启用 `Spring Boot` `build-info`，经 `BuildProperties` 可选注入读取，Bean 缺失时不阻断启动、返回 null 且键不省略）、`SessionApiController` 经 `SessionManager`（会话读写；`SessionStore` 只由 `SessionManager` 使用）、`ScheduleApiController` 的状态与执行历史读写经 `agentos-core` 的 `ScheduledTaskStore` 接口（`#15` 列表、`#16` 执行历史、`#18` 启停状态更新），立即执行（`#17` 经 `AgentScheduler.runNow`）与存在性/「无定义」判定（`#15` 列表过滤与 `taskRemoved`、`#16` 非空结果 `taskRemoved`、`#18` 启停前置校验均经 `AgentScheduler.isTaskDefined`）触达 `AgentScheduler`；`RunNowResult` 三分支到 `{started, sessionId}` 或 HTTP 404 `SCHEDULE_NOT_FOUND` 的映射，以及 `#15`/`#16`/`#18` 响应中运行时字段 `taskRemoved` 的附着（`#18` 200 响应恒为 `false`）均在该 Controller 的响应装配处完成（线上契约见 api.md - `§3.2 收尾 8 个（第四周交付）`、api.md - `§3.3 端点注` 与 api.md - `§4 失败路径契约（errorCode 权威归属表）`）。`ScheduleApiController` 全部四个端点（`#15`–`#18`，含 `POST /api/v1/schedules/{id}/run`）的 HTTP 可用面与 `AgentScheduler` 的装配面同界——无调度器的进程不暴露这四个端点（仅 `serve` / `gateway` 模式同界装配，见 `8.6 三种运行模式` 与 `10. 项目工程结构` 的「`agentos-boot`」行）；其余 Controller 委托核心层服务的既有表述不变。此外，`#1`/`#2`/`#5`/`#7` 四个入口端点（分属 `SessionApiController`、`AgentApiController` 与 `MemoryApiController`）的 Agent 存在性双判据校验统一调用 `agentos-core` 的只读组件 `AgentExistenceChecker`，目录探测为 `INDETERMINATE` 时不受理、收口 `500 INTERNAL_ERROR`，`LongTermMemoryView` 不承担 Agent 存在性校验（详见 `8.2 Profile 配置` 的 (2)）；`ScheduleApiController` 四个端点（`#15`–`#18`）遇目录探测为 `INDETERMINATE` 时同由 `GlobalExceptionHandler` 收口 `500 INTERNAL_ERROR`（详见 `8.2 Profile 配置` 的 (2) 与 `8.5 定时任务（第三种触发源）` 的 (5)）。

#### (3) `GlobalExceptionHandler` 模块

统一异常处理，把异常转成标准 JSON 响应信封 `ApiResponse`（`code`、`message`、`data`、`timestamp`；成功与错误共用一个信封）。全部端点自第三周交付起，成功与错误响应均包此信封（权威口径：api.md - `§0 先看结论（5 条）` 第 1 条）；`GlobalExceptionHandler` 第三周交付时即采用同一结构返回错误，后续复用、不另建 ErrorBody。

#### (4) OpenAPI 文档模块

通过 `springdoc-openapi` 自动生成 OpenAPI 3.0 文档，暴露在 `/swagger-ui`（随第三周交付）。

### 7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）

> 需要用户身份的端点经 `X-User-Id` 请求头传入，缺省 `default`；核心阶段自报、无验证（认证属扩展阶段，见 `7.5 核心阶段不做的部分`）；非法头值（不符合 `[a-z0-9-_]{1,32}` 格式约束）在适用端点（`#1`/`#5`/`#7`）由 Controller 校验并返回 400、不做静默转换；`#2`（user 以 Session 为准）与 `#17`（user 以 `schedules.user` 为准）忽略 `X-User-Id` 请求头，携带非法值亦不返回 400（契约见 api.md - `§2 通用规则`）。
>
> 请求/响应体、参数约束、错误码全集等线上契约细节统一见 docs/design/detail/api.md；#2/#5 成功响应的 `lastTermination` 取处理结束后从 sessions 表读回的库值（收尾 UPDATE 写入失败时为旧值，可能为 null；见 `4.3 关键设计点` 的 (5)、api.md - `§3.3 端点注` 注 9）；本节保留端点清单与设计考虑。

#### (1) 会话管理（4 个）

1. `POST /api/v1/sessions`（创建：请求体指定 profile，user 取 `X-User-Id` 头（缺省 `default`，落 sessions 表 `user_id` 独立列）；由 `SessionManager` 生成四元组 session_id（`<channel>-<user>-<profile>-<uuid>`）并随响应体返回）
2. `POST /api/v1/sessions/{id}/messages`（发消息：user 以 Session 为准，请求头忽略、非法头值亦不报 400）
3. `GET /api/v1/sessions/{id}`（单查：返回 7 项元数据（session_id、profile_name、channel、user_id、created_at、last_active_at、last_termination）+ messages 全量）
4. `GET /api/v1/sessions?cnt=<N>`（列表：按 last_active_at 倒序取前 N（缺省 100），各触发途径不区分；每项 3 字段 session_id / last_active_at / messages 首条预览（无 messages 则空串））

（原 `DELETE /api/v1/sessions/{id}` 归档端点移扩展阶段——核心阶段无删除 API，见 `7.3 扩展阶段补齐的端点`；DELETE 出、GET 列表进，基础 10 / 总数 18 数字不变。）

> **同一会话并发发消息的行为定义（同会话并发裁决，2026-09-25；2026-10-05 轮原子提交裁决改写提交粒度）：** 平台层不设闸——无锁、不排队、不拒绝。并发请求各自在起点读"当时已提交"的快照、各自线性展开，消息按轮原子提交落库：**轮级原子穿插**（单写者下事务串行，每轮整轮原子入库、轮内消息行 id 连续；穿插只发生在轮与轮之间，单请求内部顺序完整）。客户端超时重试在两次尝试都完成时产生重复完整轮，业务方自律避免向同一会话并发发送。并发请求各自在 finally 写 `last_termination`/`last_active_at`，终态取最后完成者；失败标记可能被后完成请求覆盖；失败追溯优先以审计表为准（钟推另以 `task_executions` 为补充来源），审计缺行时追溯能力下降。发消息进行中单查会话仅见已完成轮（进行中的轮整轮未提交、不可见）；单查的元数据与消息分两次读取、不保证跨表快照一致（实施期可用 `readOnly` 只读事务消除，二选一）。风险面仅 Web 多轮会话：CLI 单进程顺序输入，invoke/钟推每次新建单轮会话。

#### (2) Agent 调用（1 个）

1. `POST /api/v1/agents/{name}/invoke`（无状态调用：每次调用创建一个新 Session（单轮），channel=`invoke`（独立常量）、user 取头值；消息按轮原子提交（单轮会话即整轮一次事务），终止收尾写 `last_termination` 与 `last_active_at`（一次更新）；响应体返回本次 session_id 及最终回复（契约细节见 api.md），供业务系统查 `GET /api/v1/sessions/{id}`。无状态指不留活跃会话，审计与记忆照常落）

#### (3) Profile / Memory / Tool 信息（3 个）

1. `GET /api/v1/profiles`
2. `GET /api/v1/memory?agent=<name>`（agent 必选；`X-User-Id` 头定用户，缺省 `default`）
3. `GET /api/v1/tools`

#### (4) 系统状态（2 个）

1. `GET /api/v1/health`
2. `GET /api/v1/info`

#### (5) 收尾追加（8 个）

"收尾"均指第四周的收尾工作，下同。notify-channels CRUD 4 个（GET 列表/POST 注册/PUT 更新/DELETE 删除，见 ``6.8 通知推送（`NotifyTools`）``）＋ schedules 管理 4 个（见 `8.5 定时任务（第三种触发源）`）

### 7.3 扩展阶段补齐的端点

**`Agent` 目录的上传/查看/更新/删除**（业务方通过 API 而不是手动把目录丢进 `.agentos/agents/` 来创建新 Agent，含一句话生成 `AGENT.md`，这才是"纯 API 定义一个新 Agent"的完整闭环）；Memory 的 append/clear/search；Tool describe 和调用历史；LLM call 历史和 token 统计；**AgentScheduler 调度定义的增删改**（改某个 Agent frontmatter 的 `schedules` 定义；按 Agent 查询其 schedules 定义也在本项，区别于 `8.5 定时任务（第三种触发源）` 已交付的按任务查运行状态）；Webhook 触发；SSE 流式响应；Prometheus metrics；Session 清理 `DELETE /api/v1/sessions/{id}`（核心阶段原"归档"端点移入，届时语义=真删除/清理——核心阶段会话数据永久保留、无 DELETE API，见 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）`；删除时应用层同删 `session_messages` 消息行——外键未启用、无级联，同会话并发裁决 2026-09-25）；Session messages 分页查询（核心阶段单查返回 messages 全量、不分页，扩展阶段支持分页）、task_executions 执行历史与 Agent 目录删除后遗留 scheduled_tasks 孤儿行的清理/归档策略（M3，2026-09-26；孤儿行处置随 2026-09-29 E1-A（修订）并入本挂账）；管理台展示 generate 会话（channel=`generate`、profile_name=`nan`，定义见 `9.2 SQLite 关系型数据`）时 profile 段 `nan` 的呈现方式届时随管理台一并定——核心阶段仅 API/Swagger 原始 JSON、无管理台展示面（2026-10-09 Q5（generate 会话化）裁决）。

Skill 安装／升级／卸载入口：卸载须检查引用，被引用默认拒绝并返回引用它的 Agent；落点与语义随端点定稿补。引用检查按需现扫各 Agent 目录 `skills/` 软连接，不建反向索引、不新增持久状态。

> **核心阶段为什么不做：** 核心阶段"定义一个 Agent"的路径是业务方手写一个 `.agentos/agents/<name>/` 目录（`AGENT.md`[+ 脚本 / 子指令]）、重启生效（AGENT.md 正文与 Skill 绑定的修改因 `ContextLoader` 每次组装 prompt 都重新读取、不需要重启也能生效；frontmatter 派生字段需重启，见 `8.3 上下文加载（Bootstrap + AGENT.md 正文）`），核心阶段不提供 Agent 定义类写端点（Agent 目录创建/更新/删除；收尾（第四周）交付的 notify-channels 与 schedules 端点管理的是运行数据、不属 Agent 定义），这跟"业务系统通过 API 动态创建新 Agent"是两件事——后者需要 Agent 目录上传接口（含一句话生成）、`AgentScheduler` 的运行时增删接口一起补齐，缺了这条链路就不完整，所以放在同一批扩展阶段一起做，不拆开先做一半。

### 7.4 关键设计点

- **错误码规范：** 标准 HTTP 状态码加内部错误码（400 参数错误、404 资源不存在、500 内部错误、503 Provider 故障、504 总超时；内部错误码=errorCode 封闭集，封闭值与失败响应形状见 api.md - `§4 失败路径契约（errorCode 权威归属表）`）。
- **CORS：** 核心阶段开放所有源方便调试，扩展阶段加白名单。
- **请求大小限制：** 单条消息最大 32KB。Session 单查返回 messages 全量、核心阶段不分页（扩展阶段支持分页）；会话列表条数由 `cnt` 参数控制（缺省 100）。
- **超时：** 分步预算，不硬编码。三档默认值一律在 `application.yaml`：LLM 单次调用默认 60s（`agentos.timeout.llm`）、Tool 单次执行默认 30s（`agentos.timeout.tool`）、Agent 调用循环总超时默认 300s（`agentos.timeout.total`），超总超时返回 504（三档全局键与下方 MCP 握手键共四档全局超时键统一归 `agentos-core` 的纯 Java `record` 不可变配置对象 `AgentOSTimeoutProperties` 承载，由 `agentos-boot` 经 `Spring Boot` `Binder` 在启动配置绑定期统一执行构造器绑定与正时长预检——取值均须为正时长，非正或不可解析时启动失败并报错键名，缺失取缺省，与是否配置 MCP server 及 server 数量无关，不经 `ConfigLoader`，各模块按需注入，规范见 `8.8 配置与密钥加载`）。**按 Agent 覆盖仅限 Tool 单次执行超时与总超时两档**（Profile `settings.timeout`，键 `tool`/`total`）；**LLM 单次调用超时仅全局、不按 Agent 覆盖**——该超时在 Spring AI 底层 HTTP 客户端构建时定死，调用时的 options 参数无超时字段可携带；"LLM 超时按 Agent 覆盖"已经设计评审（2026-09-17，Q5）从需求层移除、扩展阶段亦不列，重新引入须有新需求场景并实测框架能力（裁决记录见 DemandAnalysis.md - `12. 风险与未决事项` 注）。三档计时与打断机制：LLM 单次调用超时 = 底层 HTTP 客户端连接/读取超时（全局值）；Tool 单次执行超时 = 各执行器自带超时机制（Shell 进程等待超时、HTTP 连接层超时；MCP 工具调用的 `requestTimeout` 只取该档的全局值，规则见本节「MCP 超时」条）；notify 发送复用 Tool 档预算（`agentos.timeout.tool`，取当前调用生效值，含 Profile `settings.timeout.tool` 覆盖）；总超时 = `ReActLoop` 在每步开始前检查累计用时——因此总超时不是立刻打断，实际最大超出 = 当前正在执行那一步的剩余预算；打断收尾按 `4.3 关键设计点` 执行（Web 返回 504、CLI 打印超时说明、钟推记 `task_executions.success=false`）；本轮零提交（未落库的轮视为未完成，不报进度）、审计照留，finally 写终止标记与 `last_active_at`（一次更新；同会话并发裁决，2026-09-25；2026-10-05 轮原子提交裁决）。
- **MCP 超时：** MCP 的两档超时仅全局，不按 Agent 覆盖（2026-12-01 裁决，2026-12-03 补正）。SDK 的 `requestTimeout` 与 `initializationTimeout` 都是 MCP 客户端构建器的设置，在构建时定死，调用入口不带超时参数（mcp 0.17.0：`McpClientSession.sendRequest` 与 `McpSyncClient.callTool` 各只有一个签名，2026-12-01 核实）；一个 server 一个会话，全体 Agent 共用。`requestTimeout` 取 `agentos.timeout.tool` 的全局值（缺省 30s）；Profile `settings.timeout.tool` 对 MCP 工具调用不生效，对 shell、http、notify 的执行超时照常生效。`initializationTimeout` 取 `agentos.timeout.mcp.initialization-timeout`（缺省 20s）；四档全局超时键的绑定与正时长预检统一在 `agentos-boot` 绑定 `AgentOSTimeoutProperties` 时完成（与 server 数量无关，零 server 亦触发校验，不经 `ConfigLoader`），`McpClientService` 注入已校验的 `AgentOSTimeoutProperties` 并在初始化期执行下方握手取小告警。握手等待取两键较小者：`initialize` 请求经 `sendRequest` 发出，受 `requestTimeout` 约束，整个握手另受 `initializationTimeout` 约束。启动时 `agentos.timeout.tool` 的全局值小于 `agentos.timeout.mcp.initialization-timeout`，记一条 WARN，写明两个值与握手实际生效的值。`tools/list` 这类非工具调用请求同受 `agentos.timeout.tool` 全局值约束。按 Agent 覆盖 MCP 超时的重新引入条件同 LLM 档（本节「超时」条）：须有新需求场景并实测框架能力（SDK 提供逐次调用的超时入口）。
- **HTTPS：** 应用内只出 HTTP、不做 TLS——内网部署下证书管理不上收到每个应用；需要 HTTPS 由企业侧反向代理终结 TLS 后转发，`server.ssl` 不启用、不列实现项（2026-09-26 裁决，对应 DemandAnalysis.md - `8.5 安全`）。

### 7.5 核心阶段不做的部分

- 认证机制（无认证假设内网，扩展补 API Key 加 JWT；设计评审 P13 决议 2026-11-02：无认证的 notify-channels 注册可指向内网 webhook，风险已接受、不修）
- 流式响应 SSE
- WebSocket
- RBAC 权限
- 限流

这些放扩展阶段。

### 7.6 业务系统集成场景

- **同步调用**（最常用，业务系统调 invoke 等返回，适合 stateless 短任务）
- **会话保持**（先创建 Session 再多次发消息，适合连续对话）
- **Webhook 触发**（告警系统、CI/CD、外部调度系统调 Agent，打通监控的感知到分析到行动闭环；端点属扩展阶段，见 `7.3 扩展阶段补齐的端点`——核心阶段外部事件源可自行定时调 invoke 代替）
- **跨语言集成**（任何能发 HTTP 请求的语言都能接，核心阶段不出 SDK，扩展阶段才出）

---

## 8. 支撑模块

五大核心能力之外，AgentOS 还有几个支撑模块让整个系统跑起来。这些不是运行时内核的核心能力，但缺一不可。

### 8.1 工作区初始化

**`InitCommand` 模块。** `agentos init` 命令的执行逻辑，创建 `.agentos/` 工作目录及完整结构：

```text
.agentos/
├── agents/            # 每个子目录 = 一个 Agent（AGENT.md + skills/软连接 + scripts/ REFERENCE.md）
├── skills/            # 公共 Skill 实体库（SKILL.md + 可选附属资源）
├── memory/            # 长期记忆根目录（按 <agent>/<user>/ 分档，首次 save_memory 时自动创建；见 `5.1 模块组成`）
├── mcp-servers.yaml   # MCP 配置
├── logs/              # 日志
├── bootstrap/         # Bootstrap 目录：Bootstrap 条目只能指向本目录及其子目录下的文件，见 `8.3 上下文加载（Bootstrap + AGENT.md 正文）`
│   ├── AGENTS.md      # 项目级 agent 行为说明
│   ├── SOUL.md        # 默认 agent 人格定义
│   └── USER.md        # 用户偏好
└── agentos.db          # SQLite（本命令不创建；由 JPA 在首次启用 SQLite 持久化时自动创建，核心阶段 7 张表见 `9.2 SQLite 关系型数据` 与 DemandAnalysis.md - `5.1 工作区初始化`）
```

**`.agentos/` 软连接处置约定（2026-12-03 裁决）。** 本工作区按「只在跟随能显著获益处跟随、简化复杂度」原则分四类处置软连接（本段为 `.agentos/` 目录树配套的全局约定，非 `InitCommand` 专属逻辑）：① **业务跟随（仅 Skill）**：Agent 目录 `skills/` 下的相对软连接跟随指向 `.agentos/skills/` 公共实体，以支持公共 Skill 复用与统一升级（见 `8.3 上下文加载（Bootstrap + AGENT.md 正文）`）。② **安全路径比较在同一真实路径空间进行**：公共 Skill 根边界校验、Sandbox 匹配期校验与工作区只读文件浏览，都在同一真实路径空间内比较——公共 Skill 根与工作区只读文件浏览的两侧按 `toRealPath()` 解析，Sandbox 匹配期只解析被校验的目标路径一侧，白名单模式由管理员填写真实绝对路径、不做磁盘解析（保持配置期纯词法校验），以兼容祖先含软连接并封堵目录穿越与运行数据泄露（工作区只读文件浏览仅开放定义目录、按本段第 ③ 类的拒绝规则先验目录非软连接并拒绝运行数据与根级文件，合法三根范围与校验细则见 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``；其余细则见 `6.7 Sandbox 检查`、`8.3 上下文加载（Bootstrap + AGENT.md 正文）`）。③ **目录级、用户路径列表与删除根目标拒绝**：`.agentos/agents/<name>` 目录条目（启动扫描、存在性判定、隐式放行、CLI/API 列表与创建）、`bootstrap/` 目录自身与 Bootstrap 全部条目均拒绝软连接；删除入口仅在删除根目标（`agents/<name>` 或 `memory/<name>` 本体）本身是软连接时拒绝删除，合法目录内嵌套的软连接（如 `skills/*`）只删链接本身、绝不跟随删目标（见 `8.2 Profile 配置`、`8.3 上下文加载（Bootstrap + AGENT.md 正文）`、`8.5 定时任务（第三种触发源）`、`8.7 命令行工具`）。④ **其余不检查**：`.agentos/` 及以上祖先、`agents/`/`memory/`/`logs/` 容器目录自身、固定单文件本体（`AGENT.md`、`mcp-servers.yaml`）及运行数据日常读写（`MEMORY.md`、`logs/`、`agentos.db`）不做软连接检查，按操作系统默认行为读写。

创建目录、写默认模板。`agentos init` 幂等，边界细则（2026-10-01 Q8（init 幂等边界）裁决，细化 DemandAnalysis.md - `5.1 工作区初始化` 的"不覆盖"口径）：①目录缺失则补建——五个子目录（agents/、skills/、memory/、logs/、bootstrap/）任一被删，重跑 init 重建空目录（init 在动手建目录与写模板前先判 `Files.isSymbolicLink`，其中 `bootstrap/` 自身是软连接（含断链软连接）时不创建、不写入任何文件，打印软连接原因并非零退出，与上方软连接处置约定段的第 ③ 类同口径；其余四项（`agents/`、`skills/`、`memory/`、`logs/`）自身不做软连接检查）；②文件缺失则跳过不补——Bootstrap 文件（`bootstrap/` 下的 AGENTS.md / SOUL.md / USER.md）与 mcp-servers.yaml 被删除即视为用户不要，init 不恢复模板；③文件已存在则一律不覆盖——哪怕内容为空（口径承接 DemandAnalysis.md - `5.1 工作区初始化`）。有意取舍：用户删掉或清空的模板文件不会被 init 恢复，需要时新建一个临时工作区跑 init 取回模板，或手工重写。配套防回归测试：删除 `bootstrap/SOUL.md` 与 logs/ 后重跑 init，断言 logs/ 已重建、`bootstrap/SOUL.md` 仍不存在、其余生成物内容未被改动；清空 `bootstrap/SOUL.md` 内容后重跑 init，断言其内容仍为空（未被模板覆盖）；删除整个 `bootstrap/` 目录后重跑 init，断言 `bootstrap/` 已重建为空目录、三份模板文件不恢复；`bootstrap/` 自身为软连接（含断链软连接）时重跑 init，断言非零退出、打印软连接原因、软连接与其目标完好、无文件写入；落位见各阶段实施计划。init 只建 `memory/` 空根目录、不预建具体记忆档（首次 `save_memory` 时按 `<agent>/<user>/` 自动创建，见 `5.1 模块组成`）；init 本身不创建 Agent，第一个 Agent 由 `agentos profile create <name>` 生成——该命令组名沿用 profile，实际操作的是 `.agentos/agents/` 下的 Agent 目录：生成一份最小 `AGENT.md` 模板（与 DemandAnalysis.md - `5.2 定义一个 Agent：AGENT.md` 一致）。`init` 生成的 `mcp-servers.yaml` 模板注释载明 server 名规则：`[a-z0-9-_]`、长度 ≤24、禁含 `__`、禁以 `_` 结尾（规则依据见 `6.4 Plugin Tool 方式二：自己写 MCP server`）——server 名的作者是在模板上写配置的用户，规则写在模板里才会被看到。模板另给出 `args` 的写法示例——`command` 只写可执行文件，参数逐项写在 `args`——并注明 `env` 的敏感值写 `${环境变量名}` 占位符，每条只接受五个字段、顶层只有 `servers:`（规则见 `6.4 Plugin Tool 方式二：自己写 MCP server` 的「`mcp-servers.yaml` 字段规则」段）。`agentos profile create` 生成的 `AGENT.md` 模板对 `schedules.id` 注释载明 Agent 内唯一约束与字符集规则（`[a-z0-9-_]`、禁含 `__`、禁以 `_` 结尾；全局寻址用组合 task_id = `<agent>__<id>`，2026-09-29 E1-A（修订）裁决，见 `8.2 Profile 配置` / `9.2 SQLite 关系型数据`）。模板注释并载明 Agent 目录名保留字——禁用 `nan`（generate 会话 profile 哨兵，规则见 `8.2 Profile 配置`；2026-10-09 Q5（generate 会话化）裁决）。模板 `schedules` 段注释另载明两件事：`timezone` 可选、缺省 = 进程系统时区；cron 表达式为 Spring CronTrigger 六段式并给一行示例（2026-09-30 Q6 裁决，规则见 `8.5 定时任务（第三种触发源）`）——规则写在模板里才会被看到（与 mcp-servers.yaml 的 server 名规则同一先例）。模板 `name` 字段填入命令参数 `<name>` 的值，注释载明「必填且必须等于 Agent 目录名，不一致启动时不注册」（规则见 `8.2 Profile 配置`）；最小模板并包含 `provider` 块（注明 `provider` 与 `provider.name` 核心阶段必填），注释载明 frontmatter 只接受定义清单内的键及 `channels` 核心阶段允许值 `cli`（规则见 `8.2 Profile 配置`）。

### 8.2 Profile 配置

#### (1) `AgentLoader` 模块

扫 `.agentos/agents/` 各子目录，`deriveProfile` 把每个 `AGENT.md` 的 frontmatter 派生成一个 `Profile`，注册到 `ProfileRegistry`。`deriveProfile` 派生时另做两项与目录形态相关的检查：① frontmatter 顶层 `name` 必填且必须等于 Agent 目录名（`.agentos/agents/` 下该 Agent 子目录的名字；DemandAnalysis.md - `5.2 定义一个 Agent：AGENT.md` 的「name（= 目录名）」注释由此校验兑现）——不一致按校验失败处置：该校验归 `deriveProfile`，启动扫描、扩展阶段 `POST /api/v1/agents`、`WorkspaceWatcher` 三条注册路径共用同一段派生代码，启动扫描内的失败按下句的「不注册、不阻断启动、记错误日志」处置，其余注册路径按各自入口的既有失败处置返回错误或跳过并记日志（与 ``(2) `ProfileRegistry` 模块（归 `agentos-core`）`` 的运行期分流同源）；会话 `profile_name`、组合 task_id = `<agent>__<schedule-id>` 的 `<agent>` 段（`9.2 SQLite 关系型数据` 定义为 Agent 目录名）、记忆档 `<agent>/<user>/` 分档、`profile delete <name>` 的删除目标都以这个统一名字为键，名字与目录名分叉会让这些键各指一处，必须在注册期拦下（2026-10-27 裁决：不注册，不取「以目录名为准」的宽松口径）。② Agent 目录本身是软连接（含断链软连接）时按配置断言失败处置——不注册、记 ERROR 日志、不阻断启动（2026-12-03 裁决，见 `8.1 工作区初始化` 的「`.agentos/` 软连接处置约定」段）：启动扫描枚举 `.agentos/agents/` 子目录时按不跟随软连接的语义判目录（`Files.isDirectory(p, LinkOption.NOFOLLOW_LINKS)`），遇软连接条目跳过并记 ERROR 日志（含条目名与原因），遇非软连接的普通文件（如 `.DS_Store`、`.gitkeep`）静默忽略、不记 ERROR；`deriveProfile(agentDir)` 自身入口同样先判 `!Files.isSymbolicLink(agentDir)`（三条注册路径与直接调用共用同一口径）；扩展阶段 `WorkspaceWatcher` 运行期注册路径与本条同口径。配套防回归测试：①frontmatter 顶层 `name` 与目录名不一致 → 该 Agent 不注册、记错误日志、启动不阻断；②Agent 目录为软连接（含断链软连接） → 不注册、记 ERROR 日志、不阻断启动；落位见各阶段实施计划。启动时做合法性校验：Provider（`provider` 与 `provider.name` 核心阶段必填）是否存在、`tools` 字段列出的工具名是否已注册（存在性校验经 `agentos-core` 的 `ToolCatalog` 接口、走列表方法取实例全量，按描述符的 `source` 判定：只认内置与方式三裸名；写了 `<server>__<工具>` 式 MCP 全名会在此报错——MCP 工具不经 `tools` 字段治理，见 `6.6 ToolRegistry`；被来源名断言挡下而未注册的工具视同未注册，把它写进 `tools` 的 Agent 会在启动校验中失败、整个 Agent 不注册）、frontmatter `mcp-servers` 引用的 server 名是否存在于 `mcp-servers.yaml`（存在性经 `agentos-core` 的 `McpServerCatalog` 接口取数，存在的定义见 `6.4 Plugin Tool 方式二：自己写 MCP server`）、`channels` 合法性（归 `deriveProfile`、三条注册路径共用：每项须含必填非空字符串 `name`，`name` 须在 `agentos-core` 的封闭渠道枚举内，核心阶段只有小写 `cli`，列表内 `name` 重复校验失败，空列表通过；`config` 可选，写空值按未声明，非空时须为映射且每个键须为非空字符串；核心阶段仅校验合法性、不影响任何触发路径——所有已注册 Agent 均可被 CLI / Web / 钟推和 `runNow`（定时任务手动触发）触发，按渠道过滤归扩展阶段；2026-09-29 Q2（channels）裁决）、`bootstrap` 路径与软连接断言（归 `deriveProfile`、三条注册路径共用：条目须为 `.agentos/bootstrap/` 下的非空相对路径，在规范化之前不得含 `..` 段、不得为绝对路径，且自 `bootstrap/` 目录段自身起向下逐段检查至首个不存在段时，已存在段不得是软连接且非末段须为目录；空列表通过、`bootstrap/` 目录不存在时通过；Bootstrap 文件缺失不阻断注册，加载期降级见 `8.3 上下文加载（Bootstrap + AGENT.md 正文）`）、`identity.prompt` 与 `identity.display-name`（非空值须为字符串）及 `provider.temperature`（非空值须为有限数字，排除 `NaN`/`Infinity`）的类型断言（归 `deriveProfile`、三条注册路径共用；核心阶段 frontmatter 不解析占位符，不设占位符校验项）、frontmatter 声明的 `settings.model`（如声明）是否属于对应 Provider 的可用模型清单（清单取数经 `agentos-core` 的 `ProviderCatalog` 接口，校验职责与失败处置不变；`*_MODEL_LIST`，即 model-config.md - `2.2 脚本注册区的命名模式` 承诺的"校验"职能由此项兑现）、frontmatter 中的 user 字段（`schedules.user`）是否符合格式约束（`[a-z0-9-_]{1,32}`，见 `5.1 模块组成` / `9.2 SQLite 关系型数据`）、frontmatter `schedules` 的 id 是否与同 Agent 内其它 schedule 撞名（Agent 内唯一，2026-09-29 E1-A（修订）裁决——替代 2026-09-26 E1-A 的"跨 Agent 全局唯一"口径；同 Agent 内同 id 后条跳过并记 ERROR 日志，对齐 `6.4 Plugin Tool 方式二：自己写 MCP server` 的列表撞名口径，列表有序故牺牲者确定）、Agent 目录名与 `schedules.id` 的字符集约束（`[a-z0-9-_]`、禁含 `__`、禁以 `_` 结尾——`__` 为组合 task_id = `<agent>__<id>` 的分隔符，规则约束与 `6.4 Plugin Tool 方式二：自己写 MCP server` 的 server 名同款，保证组合键分隔符无歧义、可人工判读），并含保留字校验：Agent 目录名禁用 `nan`（generate 会话的 profile 哨兵，2026-10-09 Q5（generate 会话化）裁决；`schedules.id` 不受限——哨兵不进入 schedule 命名）、frontmatter `cron` 须可被 Spring `CronTrigger` 解析（六段式）、`timezone`（如声明）须可被 `ZoneId.of` 解析（2026-09-30 Q6 裁决；任一失败仅该条 schedule 跳过并记 ERROR 日志，Agent 本体照常注册，对齐同清单撞名跳过口径）、`settings.max-history-turns`（如声明）必须是 ≥1 的整数；0 或负数校验失败、frontmatter 含定义清单之外的键（清单即本节 ``(2) `ProfileRegistry` 模块（归 `agentos-core`）`` 的键树；判定对象是 SnakeYAML 解析后的映射，例外是自由映射 `channels[].config`）= 配置断言失败。校验失败的 Agent 不注册（invoke 返回 `404 AGENT_NOT_EXIST`，message 用统一措辞「Agent 不存在或未注册（可能是校验失败未注册，或已被删除）」、不点名区分未注册与已删除，契约见 api.md - `§3.3 端点注` 注 1），不阻断启动并记录错误日志（2026-09-26 M1 裁决）。

清单之外的键这一项的断言同样归 `deriveProfile`，三条注册路径共用；日志写 Agent 名与键路径（父节点本身在清单外时只报父节点不下钻，同一文件的多处一次列全，且形态与未知键检查不因标量值错误早退），不写键的值——误放的键可能带凭证。键的值形态与键树不符（含 frontmatter 缺失或根非映射、映射类键不是映射、列表类键不是列表、字符串列表的元素不是字符串或为 `null`）同样 = 配置断言失败，可选键写了空值（YAML `null`）按未声明处理；必填键 `name` 与 `provider`（含其 `name`）缺失或写了空值同样 = 配置断言失败；SnakeYAML 解析器显式关闭同映射重复键（`allowDuplicateKeys=false`，同映射内重复键按解析失败走配置断言失败）；`deriveProfile` 内任何未预期异常同样按配置断言失败处置，不阻断启动。标量键的形态同样按上面的准绳判定：字符串类标量键非空值时必须是字符串；`settings.max-iterations` 与 `settings.max-history-turns` 非空值时必须是 Java `int` 范围内 ≥1 的整数；`settings.timeout.tool` 与 `settings.timeout.total` 非空值时必须是正时长（采用 `Spring Boot` 时长格式：`ms`/`s`/`m`/`h`/`d` 简写与 ISO-8601 `PT...`，禁无单位纯数字；允许 `tool > total`，由步边界总超时兜底）；`schedules` 每个条目的 `id`、`cron`、`message` 必填且为非空白字符串（`!isBlank()`）。`schedules` 条目的结构或类型断言失败——① 条目不是映射、② 含清单之外的键、③ 标量形态不符/必填键缺失或纯空白/`id` 或 `user` 格式非法——均按本节的配置断言失败处置（该 Agent 不注册）；全部条目通过结构与类型断言后，仅 `cron` 或 `timezone` 字符串不能解析、或合法 `id` 在同 Agent 内重复的，仅跳过该条 schedule、记 ERROR 日志，Agent 照常注册。`schedules` 条目的 `id` 以列表中首个带该 `id` 的条目为准占名：后条无论首条是否被跳过，都按重名跳过并记 ERROR 日志（写后条键路径并注明与第几条重名）；`cron` 与 `timezone` 的解析在占名之后（两者均失败时两条原因合并写进同一条 ERROR 日志）。

#### (2) `ProfileRegistry` 模块（归 `agentos-core`）

Agent 派生 `Profile` 的内存索引，供 `agentos-core` 内部按 name 快速查找，并向 `agentos-web` 与 `CliChannel` 提供只读快照 `list()`（见本小节后文与 `8.4 Channel 接入`）。派生自 `AGENT.md` frontmatter 的字段：`name`、`description`、`identity`（可选，含 `display-name`、`prompt`：`display-name` 为自由文本展示名，可含中文、不要求唯一、不参与任何键，核心阶段用于 `agentos chat` 交互提示符；派生时两步归一化——先逐码点将控制字符 `Cc` 与空白字符 `Zs`/`Zl`/`Zp`（`Character.getType(cp) == Character.CONTROL || Character.isSpaceChar(cp)`，不含格式字符 `Cf`）逐个换成普通空格且不合并连续空格，再去首尾普通空格，不设长度上限；缺失、空值或归一化后为空串时在全部 M1 断言通过后物化为 `name` 并每次派生记一条 WARN 含 Agent 名，幂等比较覆盖归一化并物化后的值；`prompt` 缺失、空值或 `String.isBlank()` 为空时规范化为 `null`，非空时按字面拼在 `AGENT.md` 正文之前并空一行，见 `4.2 模块组成`）、`provider`（必填，含必填 `name` 与可选 `temperature`：`temperature` 可空，为 `null` 时采用 Provider 侧两级默认，非空时经每次调用 options 带上，见 `3.1 模块组成`；模型不固定在 provider 块，按三级选择：Provider 缺省取环境变量 `*_DEFAULT_MODEL` → Agent 级覆盖用 frontmatter `settings.model`（派生进 Profile）→ 运行时动态路由；切换靠每次调用的 options 参数带 model，不走环境变量。详见 docs/design/detail/model-config.md）、`tools`、`mcp-servers`、`channels`（`name` 派生为 `agentos-core` 封闭渠道枚举值，核心阶段只有 `cli`）、`schedules`（id、cron、timezone、message、user——timezone 可选，缺省 = 进程系统时区（规则见 `8.5 定时任务（第三种触发源）`）；user 可选，定时触发的会话与记忆身份，缺省 `default`，见 `8.5 定时任务（第三种触发源）` / `5.1 模块组成`）、`bootstrap`（缺失或空值时由 `deriveProfile` 直接物化为缺省三份 `AGENTS.md`、`SOUL.md`、`USER.md`，位于 `.agentos/bootstrap/`；显式列表替换缺省，空列表 `[]` 即零份，幂等比较覆盖物化后的列表；派生期路径断言见本节 (1)，核心阶段拒绝软连接，扩展阶段如纳入须另行设计）、`settings`（`max-iterations`、`max-history-turns`、`model`（Agent 级模型覆盖；三级选择与出处见 model-config.md - `5.2 多 model 支持：provider 与 model 是两个维度`）、`timeout`（`tool`/`total`——仅这两档按 Agent 覆盖，LLM 单次调用超时与 MCP 超时仅全局，见 `7.4 关键设计点`））。这份清单是 frontmatter 的完整键树，也是「定义清单之外的键」与键的值形态的唯一准绳；`Profile` 及其嵌套子结构与集合字段均为不可变对象（Java `record` + 不可变集合，其中自由映射 `channels[].config` 做递归深拷贝不可变封装并兼容内部 YAML `null` 值，运行期更新走整对象替换、不原地修改，见 `8.8 配置与密钥加载`）。补两点清单没写的结构：`tools`、`mcp-servers`、`bootstrap` 是字符串列表，元素没有键；`channels` 的每个条目含 `name` 与 `config`，`config` 是自由映射，它的键由渠道适配器定义（非空时键须为非空字符串，写空值按未声明处理）。`notify_channels` 不属于 Profile 或 frontmatter；通知渠道由 SQLite 全局注册表管理，Agent 只在正文中按名称引用。核心阶段支持多个 Agent 并存，同一实例上同时可用，这是"OS"在核心阶段的最小体现。

运行时注册方法（2026-10-16 评审裁决）：`ProfileRegistry` 提供四个运行时方法——`register(Profile)`（登记或替换一个 Agent 派生的 Profile）、`remove(name)`（按 Agent 名移出索引，对不存在的 name 为空操作、不报错）、`exists(name)`（按 Agent 名判断是否在册）、`get(name)`（按 Agent 名取已注册的 `Profile`，不在册返回空，是幂等比较的取值入口）。另有一个只读取数方法 `list()`：返回 `Collection<Profile>`，是在册 Profile 的全量快照（之后的 `register` / `remove` 不改变已返回的集合），不约定顺序，供 `agentos-web` 的 `ProfileApiController` 取数（映射规则见 `7.1 模块组成` 的 (2)），也供 `agentos-channel-cli` 的 `CliChannel` 在启动时定位目标 Agent（含 `--profile` 缺省时判断已注册 Agent 的个数并列出名单，以及读取 `display-name`，见 `8.4 Channel 接入`）。注册表底座为线程安全映射（如 `ConcurrentHashMap`），四个运行时方法与 `list()` 各自原子；跨步组合（先 `exists`/`get` 再 `register`）由幂等编排保证终态一致，不要求多步原子。启动扫描、API 上传、`WorkspaceWatcher` 三路调同一组方法，运行时新增或变更经 `AgentLifecycleService.register` 编排。幂等语义：`AgentLifecycleService.register(agentDir)` 幂等——先 `exists` 判断是否在册；不在册走 `deriveProfile → ProfileRegistry.register → AgentScheduler.registerProfile` 全流程（不在册与在册有差异两支的调度侧步骤仅在装配了 `AgentScheduler` 的 `serve` / `gateway` 进程执行，无调度器的 `chat` 与只读命令进程经可选注入自动跳过调度侧注册与注销，装配面见 `8.6 三种运行模式` 与 `10. 项目工程结构` 的「`agentos-boot`」行）；在册经 `get` 取出已注册内容与本次派生结果比较，无差异跳过；有差异时索引侧直接以新派生的 `Profile` 覆盖登记（`register` 的登记或替换语义本就支持覆盖写，不产生索引查无此 Agent 的时间窗），调度侧先 `unregisterProfile` 全量注销旧句柄、再 `registerProfile` 按新列表重新注册（承接 frontmatter 中被删除的 schedule）；`AgentScheduler.registerProfile` 内部对每条 `task_id` 同理先注销旧句柄再注册新句柄；重复 `register` 同一内容终态等同一次，不依赖 API 直调与 Watcher 回声的到达顺序（2026-10-16 评审裁决）。比较覆盖 `Profile` 全部派生字段（清单即本小节既有字段全集：`name`、`description`、`identity`、`provider`、`tools`、`mcp-servers`、`channels`、`schedules`、`bootstrap`、`settings`），不设字段白名单、不规定哈希算法、不新增持久字段——漏字段是正确性问题（对应 frontmatter 变更在免重启路径下不生效、直至重启），不是性能问题。单独调 `remove` 只动索引不动调度句柄——**同一进程内**完整下线一个 Agent 必须索引侧调 `remove`、调度侧调 `unregisterProfile`，缺任一侧即分别留下索引条目或调度句柄残留；`AgentLifecycleService.register` 编排的"有差异"分支不含 `remove`——它以覆盖登记实现替换终态、不承载下线。**注销、入口存在性校验与在飞轮的关系：** 移出索引只拦未来触发、不收回已交出的对象；各入口期存在性校验（`POST /api/v1/sessions`、`POST /api/v1/sessions/{id}/messages`、`POST /api/v1/agents/{name}/invoke`、`GET /api/v1/memory?agent=<name>`，见 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` 与 api.md - `§4 失败路径契约（errorCode 权威归属表）`；以及 `AgentScheduler` 触发入口，见 `8.5 定时任务（第三种触发源）`）与在飞步边界中止共用同一**双判据**——`ProfileRegistry.exists(name)` 为假，**或**该 Agent 目录在 `.agentos/agents/` 下已不存在或本身为软连接（由 `agentos-core` 的只读组件 `AgentExistenceChecker` 统一封装：底层必须用 `Files.readAttributes(agentDir, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS)` 而非会吞 `IOException` 的 `Files.isDirectory`，返回 `PRESENT` / `ABSENT` / `INDETERMINATE` 三态，以保证下方在飞步边界遇权限不足或 IO 异常时不误中止；各调用点对 `INDETERMINATE` 的处置写在本段末，软连接口径见 `8.1 工作区初始化`）（入口期任一命中即拒绝受理、Web 端点返回 `404 AGENT_NOT_EXIST` 且不创建会话/不开启新轮，定时触发跳过本次执行）。定时触发命中双判据跳过即不留痕——不创建会话、不起轮、不写 `task_executions`、不更新 `scheduled_tasks` 运行字段，仅在进程日志记 WARN。在飞轮方面，**删除例外**——Agent 被删除后在飞的 ReAct 轮**在步边界中止**：每一步开始前做在飞中止检查（总超时检查先行、随后执行本检查，与总超时检查同位置，见 `7.4 关键设计点`）：上述双判据任一命中即中止本轮、按 `4.3 关键设计点` 收尾（写入 `agent_not_exist`，本轮零提交、审计照留）。判据查询本身失败（无法确认存在与否，如 IO 异常、权限不足）时不中止、记 WARN 日志、待下一个步边界重查。**更新不例外**——`PUT /api/v1/agents/{name}` 换配置时在飞轮继续用旧 `Profile` 对象跑完（换配置后双判据仍为真，同一判据自动涵盖，无独立条款）。同名重建为竞态相关：重建落在下一个步边界之前，在飞轮以内存中已派生的旧 `Profile` 对象继续（frontmatter 派生面不感知重建；`AGENT.md` 正文按 `8.3 上下文加载（Bootstrap + AGENT.md 正文）` 每步现读，重建后的新文自下一迭代起生效）；边界落在删除后、重建前则照常中止（正文读取失败的处置挂账，见 DemandAnalysis.md - `12.2 未决事项`）。运行时派生/校验失败（如 Watcher 回声读到半写状态的 `AGENT.md`、frontmatter 非法）：Watcher 路径按"跳过 + 记日志、不阻断"处置（对齐 ``(1) `AgentLoader` 模块`` 的 2026-09-26 M1 裁决既有口径），半写落定后的下一次事件或去抖窗口合并会重新触发注册（去抖与合并窗口见 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``）；API 路径的错误响应契约随扩展阶段端点定稿补入 api.md（挂账），此处不展开。写方法 `register` / `remove` 归 `agentos-core` 内部编排，不暴露为 Web 端点；`ProfileRegistry` 保持纯内存索引职责、不掺磁盘 I/O，运行时方法 `exists` / `get` 同样只供 `agentos-core` 内部调用，只读方法 `list()` 供 `agentos-web` 的 `ProfileApiController` 与 `agentos-channel-cli` 的 `CliChannel`（启动时定位目标 Agent，含 `--profile` 缺省时判断已注册 Agent 的个数并列出名单及读取 `display-name`，见 `8.4 Channel 接入`）取数（与 `ToolCatalog` 的读契约同款）；`#1`/`#2`/`#5`/`#7` 入口、在飞步边界与定时任务 `runOnce` 闸二的双判据存在性校验统一经 `agentos-core` 的 `AgentExistenceChecker.check(name)` 完成，定时任务 `runNow` 锁外判据 ② 与 `isTaskDefined` 判据 ② 复用其仅目录校验方法 `AgentExistenceChecker.checkAgentDir(name)`（均按不跟随软连接返回三态，不改变 `8.5 定时任务（第三种触发源）` 的 (5) 锁内单次读 `ProfileRegistry.get` 顺序；两个方法只接受非空、非 `.` 非 `..` 且不含路径分隔符（`/`、`\`）与空字符 `U+0000` 的单段 Agent 名，其余入参不触碰文件系统、直接按 `ABSENT` 返回；`check(name)` 先做单段名安全防御、再判 `ProfileRegistry.exists(name)`，最后调用 `checkAgentDir(name)`）。目录探测结果为 `INDETERMINATE` 时一律不下结论：有调用方的入口不受理、不写库，由 `GlobalExceptionHandler` 收口 `500 INTERNAL_ERROR`——Web 入口 `#1`/`#2`/`#5`/`#7` 不创建会话、不开启新轮，`POST /api/v1/schedules/{id}/run`（`runNow`，抛未受检异常且 `RunNowResult` 保持三分支）不抢任务锁、不建会话、无执行行，`PUT /api/v1/schedules/{id}` 不写表，`GET /api/v1/schedules` 与 `GET /api/v1/schedules/{id}/executions`（非空结果经 `isTaskDefined` 抛未受检异常）整个列表回 500；无调用方的 cron 到点触发（`runOnce` 闸二）不拦、记 WARN 日志、照常执行，与在飞步边界遇判据查询失败时不中止的口径同向。`INDETERMINATE` 不映射 `AGENT_NOT_EXIST` 与 `SCHEDULE_NOT_FOUND`，errorCode 封闭集不变。

### 8.3 上下文加载（Bootstrap + AGENT.md 正文）

> **调整说明：** Bootstrap 与 `AGENT.md` 正文全量注入；Agent `skills/` 绑定的公共 Skill 每迭代只注入 name/description/本地路径，正文与附属资源不预载，经 `read_file`/`shell` 按需取。

**`ContextLoader` 模块。** 仅按已物化的 `Profile.bootstrap` 列表从 `.agentos/bootstrap/` 目录读取 Bootstrap 文件（不含缺省分支——缺失或空值已在 `deriveProfile` 物化为缺省三份 `AGENTS.md`、`SOUL.md`、`USER.md`，显式列表替换缺省，空列表 `[]` 即零份，只允许读 `.agentos/bootstrap/` 及其子目录下的文件，不设旧布局存量迁移）；按列表书写顺序注入（缺省 `AGENTS.md` → `SOUL.md` → `USER.md`），条目之间按真实路径去重、保留首次出现位置（去重键是条目规范化后相对 `.agentos/bootstrap/` 的路径；条目各段已拒绝软连接，规范路径与真实路径等价，文件缺失时同样可比）。加载期每次组装 prompt 现读每份条目：先自 `bootstrap/` 目录段自身起向下逐段复查已存在的段（工作区根 `.agentos/` 本身及其以上祖先不查），任一段是软连接（含断链软连接、`bootstrap/` 目录自身）则不读、每次均记 ERROR 日志（含条目路径与该段，不降频）、跳过该份、组装继续（核心阶段拒绝软连接，扩展阶段如纳入须另行设计）；非末段已存在段不是目录、末段不是普通文件（目录、管道、设备文件等），或文件不存在/不可读时，按加载期缺失跳过该份、组装继续，每份文件（按 `normalize()` 后相对路径计）每个进程仅记一条 WARN（含文件名），同进程后续降为 DEBUG。同时现读 Agent 自己 `AGENT.md` 正文（固定单文件按操作系统默认行为读取，不做软连接检查）；每次组装 prompt 时重新扫描 Agent `skills/` 的相对软连接，验证真实目标位于公共 Skill 根（公共 Skill 根 `.agentos/skills/` 与目标两侧均按 `toRealPath()` 比较，自动兼容工作区祖先含软连接及 `.agentos/skills/` 本身是软连接，见 `8.1 工作区初始化`），只注入 Skill frontmatter 的 name/description 与 Agent 本地绝对读取路径。Skill 正文、脚本和参考不在这里预载，由模型经 `read_file`/`shell` 现取。全部无缓存，修改或重新绑定后下一迭代立即生效。

**软连接目标校验失败的降级口径：** 断链（目标已删）与逃逸（真实目标不在公共 Skill 根下）同一处置——跳过该 Skill，不注入其元数据，prompt 照常组装，记 ERROR 日志（错误信息含 Skill 名与失败原因）。单条失败不中断组装，与 `8.2 Profile 配置` M1 裁决（2026-09-26）的"不阻断、降级服务"方向一致；与 `6.4 Plugin Tool 方式二：自己写 MCP server` / `8.2 Profile 配置` 既有"跳过 + 记日志"模式同款（2026-09-30 Q3 裁决）。

### 8.4 Channel 接入

Channel 是 Agent 对外的消息接入入口，主要解决"消息进来、响应出去"。HTTP 接入归 Web Service，不在 Channel 范畴内。

**`CliChannel` 模块。** `agentos chat [--profile <name>] [--message <msg>] [--user <id>]` 命令的实现，读 stdin 写 stdout 实现交互式对话；**启动时创建一个新 Session**，`session_id` 保存在 CLI 进程内——进程退出即失联，下次启动是新会话（`--message` 单发同此）；启动后同一 Session 多轮持续，每次输入调 `AgentService.process`，支持 `/quit` 退出。交互模式的提示符以当前 Agent 的 `display-name` 开头（示例 `小助手> `）；`--message` 单发模式没有提示符。`display-name` 的归一化与缺省见 `8.2 Profile 配置`。`--user` 缺省 `default`，非法值在参数解析时显式报错拒绝、不做静默转换；`--profile` 缺省时：恰有一个已注册 Agent 则自动选用，零个或多个已注册 Agent 时报错并列出已注册名单、退出（零个时提示先执行 `agentos profile create`），不猜测（2026-09-30 Q4 裁决）；channel 常量 `cli`。扩展阶段补企业微信、飞书、钉钉、Slack 等 IM Channel，每个通过 Channel Adapter 插件机制扩展，所有 IM Channel 底层都调 Web Service 的 Agent 接口，不重复实现 Agent 逻辑。

### 8.5 定时任务（第三种触发源）

定时任务不是新增的核心能力，而是给 `AgentService` 加第三条触发路径。CLI 和 Web Service 都是"人推"——需要有人发起一次调用；`AgentScheduler` 是"钟推"——按 cron 表达式到点自动生成一条消息，调用链路跟人推完全一样，`ReActLoop` 不感知消息从哪个入口来。

![定时任务是第三种触发源：CLI/Web Service（人推）和 AgentScheduler（钟推）都调同一个 AgentService](imgs/docs-scheduler.svg)

#### (1) `AgentScheduler` 模块（归 `agentos-core`）

基于 Spring 的 `ThreadPoolTaskScheduler` 加 `CronTrigger` 动态注册任务，不用静态的 `@Scheduled` 注解，因为触发规则要按 Profile 配置动态生成，编译期写死的注解做不到。Profile 新增 `schedules` 字段声明 id、cron 表达式、时区、要发给 Agent 的消息内容——cron 表达式为 Spring `CronTrigger` 六段式（秒 分 时 日 月 周；如 `0 0 8 * * *` = 每天 08:00:00 触发）；`timezone` 可选，缺省 = 进程系统时区（Java `ZoneId.systemDefault()`，即部署机器操作系统的当前时区）——cron 的触发时刻按该时区解释，不定义则同一份配置在不同时区的机器上触发时刻不同，部署文档须提示这一依赖（2026-09-30 Q6 裁决）。同一缺省还带来第二类风险：外部数据源若按另一时区返回日界，与 `schedules.timezone` 不同值时业务语义会偏移；配置时须两处同值。仅在装配了 `AgentScheduler` 的 `serve` / `gateway` 进程启动时，扫描所有 Profile 的 `schedules` 字段逐个注册（`chat` 与只读命令进程不装配 `AgentScheduler`，启动扫描在这些进程里不注册句柄；装配面见 `8.6 三种运行模式` 与 `10. 项目工程结构` 的「`agentos-boot`」行）。

`AgentScheduler` 维护内存句柄表 `scheduledTasks`（键为 `task_id`，注册句柄时随句柄一并记录 `(ScheduledFuture, profileName, scheduleId)` 或等价内部伴生映射，供 O(1) 内存获取归属、不做字符串切分，先例见 `6.4 Plugin Tool 方式二：自己写 MCP server` 的 (2)；仅在装配调度器的 `serve` / `gateway` 进程存在，重启后由启动扫描重建，与 `scheduled_tasks` 表的持久状态分离），并提供四个对外运行时方法：① `registerProfile(Profile)`：按该 Profile 的 `schedules` 逐条执行，先调用 `ScheduledTaskStore.register` 落表，落表成功后对同 `task_id` 先调用 `cancel(false)` 取消并移出旧句柄再调度新句柄并写入句柄表（落表或调度注册失败均记 ERROR 日志、跳过挂该条调度句柄且不阻断其余任务；启动扫描与运行期注册走同一段代码）；② `unregisterProfile(profileName)`：注销并移除该 Agent 名下全部句柄（语义等同 `cancel(false)`，不中断在飞线程，不删 `scheduled_tasks` 表行，不删任务锁槽位；无句柄或未知 Agent 名时为空操作）；③ `runNow(taskId)`：手动立即执行入口，返回 `agentos-core` 的三态 `sealed interface` `RunNowResult`（`Accepted(String sessionId)` / `Busy` / `NotFound`；详见本节 `(5) 状态持久化与可管理（第四周收尾补齐）`）；④ `isTaskDefined(taskId)`：只读无锁判定该 `task_id` 是否满足三项合取存在性（供 `#15`/`#16`/`#18` 共用，定义见本节 `(5) 状态持久化与可管理（第四周收尾补齐）`）。`runOnce(taskId, profileName, scheduleId)` 为 `AgentScheduler` 的**内部方法**、不对外暴露——注册句柄时由调度回调闭合三参，到点即提交新建虚拟线程执行全链路，不查句柄表。`ThreadPoolTaskScheduler` 与虚拟线程执行器由 `AgentScheduler` 持有并随 Spring 上下文关闭而关闭：关闭时先停止调度（不再有新的到点触发），再关闭虚拟线程执行器并等待在飞任务结束。在飞触发继续跑完的规则见 `(2) 并发控制`；`scheduled_tasks` 与 `task_executions` 两张表只存状态与历史、不作为定义源，文件侧已删任务的遗留行按 `7.3 扩展阶段补齐的端点` 的挂账处置。frontmatter 中被删除的 schedule 不在新列表内、其句柄不由 `registerProfile` 注销——由 `8.2 Profile 配置` 的幂等编排先调 `unregisterProfile` 全量注销、再调 `registerProfile` 重新注册承接。

#### (2) 并发控制

每个定时任务用一把按 `task_id` 维度的非线程归属进程内互斥原语 `AtomicBoolean`（`ConcurrentHashMap<String, AtomicBoolean> taskLocks`，CAS `compareAndSet(false, true)` 抢锁、`compareAndSet(true, false)` 放锁——放锁返回 `false` 记 ERROR 告警以观测异常或重复放锁，从根消除跨线程解锁抛 `IllegalMonitorStateException` 及 `Semaphore(1)` 误双重释放破互斥的风险）防止同一任务重叠执行——上一次还没跑完，下一次触发点到了就跳过，不排队、不并行跑两份。核心阶段是单实例部署，这把锁只解决「同一进程内不重叠」，**不是**分布式锁，多实例部署下的分布式协调放扩展阶段。`AgentScheduler` 经构造参数接收每任务新建虚拟线程的 `ExecutorService`（生产由 `agentos-boot` 在 `AgentScheduler` 的 `@Bean` 方法内就地构造 `Executors.newVirtualThreadPerTaskExecutor()` 并传入，不注册独立 Bean，装配见 `10. 项目工程结构` 的「`agentos-boot`」行）派发执行：`runOnce` 到点即采集触发时刻并经 `try-catch(Throwable)` 向该执行器提交一条新建虚拟线程（不在 `ThreadPoolTaskScheduler` 默认单调度线程上执行 `isEnabled` 查库、目录 IO、建会话或 `AgentService.process`——默认池大小为 1，一次任务最长 300 秒（`7.4 关键设计点` 的总超时默认值，可被该 Agent 的 `settings.timeout.total` 覆盖；计时为步边界检查，见 `7.4 关键设计点`），直接跑会阻塞其他 Agent 的 cron 到点触发，设计评审 Q10 决议，2026-09-14），在该工作虚拟线程外层包 `try-catch(Throwable)` 记 ERROR 兜底并顺序执行「三道闸（闸一 `isEnabled` 停用、闸二 `8.2 Profile 配置` 双判据 Agent 已删、闸三 `AtomicBoolean` CAS 抢锁，任一挡下即跳过、不建会话、不留痕）→ 锁内单次读 `ProfileRegistry.get(profileName)`（读到空或其 `schedules` 中已无该 `schedule-id` 则记 WARN、跳过不留痕并在 `finally` 放锁）→ 一次提取 `(message, user, cron, resolvedZone)` 快照 → 建会话 → `AgentService.process` → `recordExecution` → `finally` 放锁」。手动立即执行 `runNow` 采用**两段锁所有权交接**：请求线程先在锁外判句柄表与 Agent 目录，再 CAS 抢锁，随后在受保护区内按同一顺序执行「锁内单次读 `Profile`（读到空或其 `schedules` 中已无该 `schedule-id` 返 `NotFound`）→ 提取四元组快照 → 同步建会话 → 提交新建虚拟线程执行」；仅在提交前异常、读空/缺 `schedule-id` 或提交失败未移交（`handedOff == false`）时由请求线程 `finally` 放锁（建会话或提交失败异常向上透传 `GlobalExceptionHandler` 收口 `500 INTERNAL_ERROR`；会话已建但提交失败留 `last_termination = NULL` 空会话行，追溯边界同 `4.3 关键设计点` 的 (5)「提交前崩溃」），提交成功后置 `handedOff = true` 将锁所有权移交工作虚拟线程并在其 `finally` 释放（请求线程不得放锁）。扩展阶段的 `DELETE /api/v1/agents/{name}` 注销或 `PUT /api/v1/agents/{name}` 换 `schedules` 只拦未来触发，不拦在飞触发：在飞触发继续用旧定义跑完（Agent 被删除的情形除外——此时在飞触发在下一个步边界中止，判据与 `8.2 Profile 配置` 的双判据同口径，`task_executions` 记 `success=false` 与 `error_message` 说明 Agent 已被删除）；注销操作不持任务锁等待、不阻塞 API 请求线程或 Watcher 线程；按任务 id 维度的 `AtomicBoolean` 任务锁继续只防同一任务重叠，不用于注销等待（`unregisterProfile` 保留 `taskLocks` 槽位不删除，防在飞期间同名重建新槽位破互斥；槽位不回收，核心阶段任务数量有限，常驻内存可忽略）——机制承载即 ``(1) `AgentScheduler` 模块（归 `agentos-core`）`` 的 `cancel(false)`。在飞那次的收尾沿用既有纪律、不因注销而改变：会话消息按 `4.3 关键设计点` 收尾（正常完成整轮一次事务；总超时、LLM 报错等异常零提交，提交失败与提交前的进程崩溃同理；提交后崩溃见 `4.3 关键设计点` 的 (5)）；`tool_invocations`/`llm_calls` 逐次即时落库；`task_executions` 照写本次执行行，即使所属任务执行期间已被注销（历史表不校验外键、孤儿行可接受，遗留行清理按 `7.3 扩展阶段补齐的端点` 挂账）。在飞轮被总超时打断时 Web 侧 504、钟推侧 `success=false` 的既有口径不变；注销（非删除场景）不新增终止语义类别，Agent 被删除的终止语义见 `8.2 Profile 配置`（`agent_not_exist`）。新句柄（换 cron 场景）自下一次触发开始生效；换 cron 后「旧定义又跑一次」属预期（在飞的旧定义跑完，非新定义未生效）。手动立即执行（`POST /api/v1/schedules/{id}/run`，无视启用状态）与忙时跳过（`started=false`）口径不变；在飞期间的手动触发按既有并发控制（同一任务不重叠）处置。「删完即干净」语义经 2026-10-17 裁决部分落地：仅 Agent 被删除的情形在步边界中止；注销/换 schedules 的在飞仍跑完。锁释放可观测性与防回归测试要求：工作虚拟线程与调度提交外层均捕获 `Throwable` 记录 ERROR 并在 `finally` 释放 `AtomicBoolean`，配套防回归测试覆盖跨线程抢锁/放锁、`runNow` 四类未移交路径放锁与 `runOnce` 异常放锁（落位见本节 `(5) 状态持久化与可管理（第四周收尾补齐）` 与各阶段实施计划）。

#### (3) 失败处理

定时任务执行失败只记日志，不能让调度器本身崩溃、影响后续任务触发；失败的这次调用依然走 `AgentService.process` 内部完整的 `llm_calls`/`tool_invocations` 审计路径，跟人推触发的失败没有区别。（2026-11-11 复核：维持“完整的审计路径”原措辞；此处“完整”修饰“路径”，不承诺审计记录完整；审计可能缺行见 `4.3 关键设计点` 的 (5)。）`task_executions` 表的写入失败只记 ERROR 日志、不重试，本次执行照常结束；该行缺失不影响本次执行的业务结果，追溯优先以 `tool_invocations`/`llm_calls` 审计表为准，并结合进程日志。到点触发路径（`runOnce`）在锁内建会话失败时，不执行、不留 `task_executions` 执行行，记 ERROR 日志（含 `task_id` 与失败原因）并在 `finally` 放锁，下一次到点照常（见本节 `(2) 并发控制` 与 `(4) 会话身份`）；手动立即执行路径（`runNow`）建会话失败由请求线程放锁并向上透传异常，由 `GlobalExceptionHandler` 收口 `500 INTERNAL_ERROR`（未受理、无执行行，见本节 `(5) 状态持久化与可管理（第四周收尾补齐）`）。

#### (4) 会话身份

钟推与 `runNow` 手动立即执行每次触发均落一个新 Session：channel 固定为 `scheduler`；user 均取该任务 `schedules.user`（缺省 `default`）——会话与记忆档同键隔离，不同用户的定时任务会话互不混流。`schedules.user` 是 frontmatter 既有结构的可选字段，不为钟推新设运行时概念。每次 cron 触发创建一个新 Session，`runNow` 手动立即执行同样创建一个新 Session（两条路径 `channel` 均为 `scheduler`、不新增常量；单轮会话：一次触发 = 一轮会话，无历史累积、无跨触发复用；`session_id` 四元组格式见 `9.2 SQLite 关系型数据`）。两条触发路径的建会话均落在**三道闸之后、执行之前**（被闸挡下的触发不建会话）：手动执行在受理路径（抢到任务锁并在锁内单次读 `Profile` 之后、提交虚拟线程之前）同步建会话，会话建好后方将 `sessionId` 随受理回执返回；到点触发在工作虚拟线程抢到任务锁并在锁内单次读 `Profile` 之后建会话（建会话失败的处置见本节 `(3) 失败处理`）。`session_id` 的值在两条路径的建会话处确定并由调度器持有，随 `recordExecution` 在执行结束时一次写入 `task_executions.session_id`（与 `9.2 SQLite 关系型数据` 的 (4) 同口径）。不复用、无物理裁剪——单轮无无限增长问题。

#### (5) 状态持久化与可管理（第四周收尾补齐）

光"到点自动跑"还不够——运营方要能看见有哪些定时任务、跑过几次、上次成没成，也要能手动补跑一次、临时停掉一个任务。为此把任务状态和执行历史落 SQLite（重启不丢），并做成可查可管的一等公民（核心阶段经 API/Swagger 操作，管理台页面放扩展阶段）：

- **两张表**（首建走 `ddl-auto=update`，建表与演进口径见 `9.2 SQLite 关系型数据`）：`scheduled_tasks` 存任务登记信息与运行状态（`task_id` 主键、`profile_name`、`cron`、`zone`、`message`、`user`、`enabled`、`next_run_at`、`last_run_at`、`last_status`、`run_count`、`updated_at`），`task_executions` 存每次执行的历史（成功失败都记：`task_id`、`session_id`、`started_at`、`success`、`error_message`、`duration_ms`）。定义来源仍是 AGENT.md frontmatter 的 `schedules`——这两张表只存"状态 + 历史"，不作为定义源，重启时从文件重新注册。
- **契约在 `agentos-core`、实现在 `agentos-storage`**（依赖倒置）：`ScheduledTaskStore` 接口（`register`/`recordExecution`/`isEnabled`/`setEnabled`/`list`/`executions`）放 `agentos-core`，`AgentScheduler` 依赖它；JPA 实现 `JpaScheduledTaskStore` 放 `agentos-storage`。`AgentScheduler` 仅在装配了它的 `serve` / `gateway` 进程启动扫描时顺带 `register` 登记（启动扫描与运行期 `registerProfile` 走同一段先落表再挂句柄代码，见本节 ``(1) `AgentScheduler` 模块（归 `agentos-core`）``），每次执行无论成功失败都在执行结束时通过一次 `recordExecution` 调用、同一事务一次写入留痕（与 constitution 审计原则（AiProgrammingGuide.md - ``3.2 `/speckit.constitution`：写 AgentOS 项目宪章`` 原则六：审计 day one 落库）同源）；`register` 的更新语义为**有则更新、无则插入**，以 `task_id`（组合键，见 `9.2 SQLite 关系型数据`）为匹配键（2026-10-01 Q7 裁决）：定义字段（`profile_name`、`cron`、`message`、`zone`、`user`）以文件为准——文件是任务定义的唯一权威，其中 `zone` 声明了写声明值、未声明每次 `register` 重算缺省值（进程系统时区，2026-09-30 Q6 裁决）；`next_run_at` 是定义的派生投影，`register` 按现行 `cron` + `zone` 重算（改 cron 重启后 `GET /api/v1/schedules` 展示即跟随）；每次执行（含 `runOnce` 到点触发与 `runNow` 手动立即执行，成功与失败均计入）结束时经同一次 `recordExecution` 调用（接收非空 `session_id` 及触发时刻、执行开始时刻等参数）在同一事务内向 `task_executions` 插入一行（除自增主键 `id` 外六字段齐）并刷新 `scheduled_tasks` 的 `next_run_at`（按锁内已取现行 `cron` + `zone` 从 `CronTrigger` 重算）、`run_count`（加一）、`last_run_at`（取该次执行的触发时刻）、`last_status`（`success` / `failed`）与 `updated_at`（本次写入时刻）（`runOnce` 到点触发与 `runNow` 手动立即执行都经这条留痕路径）——常驻运行下 `GET /api/v1/schedules` 展示不再停留在上次重启的计算值；运行字段（`enabled`、`run_count`、`last_run_at`、`last_status`）以表为准（表是状态真相源），停用等运营动作跨重启保留；`updated_at` 随本次写入刷新。新建任务（表中无对应行）：定义字段按文件落值、运行字段按默认值（`enabled=true`、`run_count=0`、`last_*` 空）。`register` 只登记文件里存在的任务、不做孤儿行清理——文件侧已删任务（已删除任务 / 孤儿行）**列表可见、不可执行、不可启停**，遗留行清理挂账 M3（见 `7.3 扩展阶段补齐的端点`）。`isEnabled` 查无表行时返回 `false` 并记 ERROR 日志告警；`setEnabled` 更新 `enabled` 与 `updated_at` 并返回与 `list` 元素同型的非空任务行快照，若查无表行则记 ERROR 日志（提示句柄与持久化表状态漂移、建议重启重建）并抛未受检运行时异常交 `GlobalExceptionHandler` 收口 `500 INTERNAL_ERROR`（不静默补建 `run_count=0` 失真行）；`recordExecution` 同事务更新 `scheduled_tasks` 若命中 0 行（表行被外力直删）亦记 ERROR 漂移告警、不静默补建失真行，`task_executions` 照常提交。`runOnce` 先看 `isEnabled`（停用则跳过、不记执行），管理台"立即执行"走 `runNow` 手动触发一次（无视启用状态）。停用任务到点跳过不经留痕，`next_run_at` 维持停用前值（至下次重启 `register` 重算，或下次手动执行 `recordExecution` 刷新为止）。停用任务被 `runNow` 手动执行照常留痕——受理并执行后经同一次 `recordExecution` 写入执行行并刷新上述字段；忙（`started=false`）与无定义（404）没有执行、不留痕。
- **四个管理端点与「存在 / 无定义」单源判据**（`ScheduleApiController`，前缀 `/api/v1/schedules`，`{id}` 即 `task_id` = `<agent>__<schedule-id>` 组合键、定义见 `9.2 SQLite 关系型数据`；与 `AgentScheduler` 同界装配，见 `7.1 模块组成` 的 (2)）：
  - **单源「存在 / 无定义」三项合取判据**：定时任务「存在」当且仅当同时满足：① `AgentScheduler` 内存句柄表 `scheduledTasks` 有该 `task_id`；② 对应 Agent 目录 `.agentos/agents/<profileName>/` 存在且不是软连接（经 `AgentExistenceChecker.checkAgentDir` 按不跟随软连接判定：保留 `runNow` 锁外先判 ① 句柄表、① 成立再探测 ②，以及锁内单次读 `ProfileRegistry.get` 判 ③ 的既有顺序；`isTaskDefined` 无锁按固定次序先判 ① 与 ③ 两项内存判据，任一不成立即落「无定义」、不再探测 ②，两项均成立才做 ② 的目录探测；探测为 `INDETERMINATE` 时 `runNow` 与 `isTaskDefined` 的处置见 `8.2 Profile 配置` 的 (2)，软连接口径见 `8.1 工作区初始化`）；③ `ProfileRegistry.get(profileName)` 非空且其 `schedules` 仍含该 `schedule-id`（覆盖扩展阶段更新配置先覆写索引再注销旧句柄的非原子并发窗口）。任一不成立即落「**无定义**」态（含已删除任务的孤儿行）。五类成因（`task_id` 拼错、Agent 未注册、Agent 目录已删、内存索引已移出、扩展阶段更新并发窗口缺 `schedule-id`）全部合并为同一「无定义」态，成因区分只进 DEBUG 日志、不进 `error_message`（统一 message 措辞与 errorCode 权威定义见 api.md - `§4 失败路径契约（errorCode 权威归属表）`）。下列四个端点统一引用本单源判据，不另立第二份清单。
  - `GET /schedules`（`#15`）列任务与状态、`GET /schedules/{id}/executions`（`#16`）查执行历史：委托 `ScheduledTaskStore` 读表并经 `AgentScheduler.isTaskDefined` 按本单源判据求取运行时派生字段 `taskRemoved`（`#15` 支持 `includeRemovedTask` 过滤，`#16` 永不返回 404，线上契约详见 api.md - `§3.2 收尾 8 个（第四周交付）` 与 api.md - `§3.3 端点注`）。
  - `POST /schedules/{id}/run`（`#17`）立即执行一次：委托 `AgentScheduler.runNow(taskId)`。`runNow` 内部先在锁外判前两项（句柄表、Agent 目录，先于忙），再 CAS 抢任务锁，抢到锁后在锁内对 `ProfileRegistry.get(profileName)` 做单次读取（兼判第三项与 `schedules` 含该 `schedule-id` 并提取 `message`/`user`/`cron`/`zone`；晚于忙，读空或缺 `schedule-id` 则释放锁落「无定义」），随后同步建会话并经两段交接提交虚拟线程（见本节 `(2) 并发控制`）。`RunNowResult` 三态在 `ScheduleApiController` 映射：`Accepted(sessionId)` → `200 {started: true, sessionId}`；`Busy` → `200 {started: false, sessionId: null}`（键不省略）；`NotFound`（含孤儿行）→ `404 SCHEDULE_NOT_FOUND`。建会话或提交虚拟线程失败时放锁并透传异常收口 `500 INTERNAL_ERROR`（未受理、无执行行）。
  - `PUT /schedules/{id}`（`#18`）启用/停用：请求体合法性校验后先经 `AgentScheduler.isTaskDefined(taskId)` 无锁核对本单源判据，落「无定义」（含孤儿行）则回 `404 SCHEDULE_NOT_FOUND` 且不写表（`enabled` 与 `updated_at` 保持原值）；有定义时经 `ScheduledTaskStore.setEnabled(taskId, enabled)` 更新并由 Controller 装配与 `#15` 单项同形的 13 字段对象返回 200（`taskRemoved` 恒为 `false`）。管理台"定时任务"页调这四个端点（核心阶段经 API/Swagger 操作，管理台页面放扩展阶段），可查可管——这是相对"管理台只读"的一处明确扩展（仅限定时任务这一子系统的运行控制）。

**配套防回归测试（落位见各阶段实施计划）：**

| 场景 | 关键断言 |
|---|---|
| 同界条件装配 | `WebApplicationType.NONE` 启动 `chat` 与只读命令时容器不含 `AgentScheduler` 与 `ScheduleApiController`；`WebApplicationType.SERVLET`（含 `@SpringBootTest + @AutoConfigureMockMvc`）两者同界装配；`WebApplicationType.SERVLET` 与 `WebApplicationType.NONE` 两种启动方式下，Spring Boot 默认 `applicationTaskExecutor` 的装配结果相同 |
| 停用任务手动执行留痕 | 停用任务经 `runNow` 受理并跑完后，`task_executions` 加 1 行，`scheduled_tasks` 的 `run_count` 加一且 `last_run_at`/`last_status`/`next_run_at`/`updated_at` 刷新 |
| 任务锁跨线程与异常释放 | ① 请求线程抢锁、工作虚拟线程放锁不抛异常且后续触发可正常受理；② `runNow` 锁内读空、缺 `schedule-id`、建会话失败、提交虚拟线程失败均放锁且同 `task_id` 不永久忙；③ `runOnce` 建会话/执行/留痕异常均放锁且不阻塞另一 `task_id` 到点触发 |
| 三项合取与表行防护 | ① 句柄/目录/索引/`schedule-id` 任一缺失落「无定义」；② `registerProfile` 落表或调度注册失败跳过挂句柄；③ `isEnabled` 缺行返 `false` 记 ERROR、`setEnabled` 缺行记 ERROR 并收口 `500 INTERNAL_ERROR`、`recordExecution` 更新 0 行记 ERROR 漂移告警 |
| 管理端点线上契约（`#15`） | 已删除任务的行带 `taskRemoved=true`，未删除任务的行带 `taskRemoved=false`；`includeRemovedTask` 缺省或为 `true` 时已删除任务出现在列表，为 `false` 时不出现，结果为空时返回 `[]`；取值不是布尔时返回 400 `INVALID_ARGUMENT` |
| 管理端点线上契约（`#16`） | 该 `task_id` 无执行记录时返回 200 与 `[]`，`task_id` 拼错时相同；有执行记录时每条记录带 `taskRemoved`，已删除任务为 `true`，未删除任务为 `false` |
| 管理端点线上契约（`#17`） | 断言见 api.md - `附录 A：契约测试（T1-T3，随实现交付）` 的「`T3`」行 |
| 管理端点线上契约（`#18`） | `task_id` 无定义时返回 404 `SCHEDULE_NOT_FOUND`，`enabled` 与 `updated_at` 保持原值；有定义时返回 200，响应对象与 `#15` 单项同形且 `taskRemoved=false` |
| 删后新触发无痕 | 删除 Agent 目录后运行实例 cron 到点触发：不新增 `sessions`/`task_executions` 行、`scheduled_tasks` 运行字段不变、记录 WARN 日志 |
| 有序关闭 | 上下文关闭后不再有新的到点触发；已在执行的任务跑完后关闭完成；上下文关闭完成后无残留非守护调度线程，进程能自行退出 |

#### (6) 核心阶段 vs 扩展阶段的边界

核心阶段的 `schedules` **定义**只能写在 `AGENT.md` frontmatter 里，仅在 `serve` / `gateway` 进程启动时跟着一起注册（装配面见 `8.6 三种运行模式`），改 cron / 新增任务要重启（或触发重新加载）才生效；第四周收尾补齐的是任务的**状态持久化与运行控制**（查看 / 执行历史 / 立即执行 / 启用停用），不含通过 API 增删改 cron 定义。"业务方通过 Web Service 上传一个 Agent 目录（`AGENT.md` 带 `schedules` frontmatter）、由此定义一个新 Agent 并让它定时自动运行"这个完整闭环，依赖的是 `7.3 扩展阶段补齐的端点` 里的两个能力——Agent 目录上传接口（含一句话生成）、`AgentScheduler` 的运行时增删接口——核心阶段这条链路要靠手动丢目录走通，扩展阶段补上后才是纯 API、免重启的闭环。

### 8.6 三种运行模式

| 命令 | 模式 | 说明 |
| ------ | ------ | ------ |
| `agentos chat` | 交互对话 | 本地 CLI 交互 |
| `agentos serve` | Web Service | 启动 REST API 服务（定时任务随 `serve`/`gateway` 一起常驻调度） |
| `agentos gateway` | 守护进程 | 核心阶段与 `serve` 同义（预挂 CLI Channel），多 Channel 挂载扩展阶段启用 |

三种模式共享同一份 Profile 配置和 Session 存储，差异在于接入层与定时调度装配面：仅 `serve` / `gateway` 进程以 Servlet Web 模式同界装配 `agentos-web` 与 `AgentScheduler`（定时任务常驻调度并暴露管理端点），`chat`（及四个只读查询命令）以非 Web 模式启动核心 Spring 上下文、不装配 `agentos-web` 与 `AgentScheduler`（装配条件见 `10. 项目工程结构` 的「`agentos-boot`」行）。

### 8.7 命令行工具

**`AgentOSCli` 模块。** Picocli 命令行入口，整个 AgentOS 的 `main` 函数，注册 13 个子命令：

```text
init
status                               # 查看配置和运行状态（DemandAnalysis.md - `5.11 命令行工具`）；无需 Spring 上下文、直接读工作区文件
chat [--profile <name>] [--message <msg>] [--user <id>]   # 交互对话；--message 发单条消息后退出；--user 缺省 default；--profile 缺省：单 Agent 自动选用，多/零个报错列名单（与 DemandAnalysis.md - `5.11 命令行工具` 同步）
serve
gateway
profile list / create / show / delete  # 操作 .agentos/agents/ 下的 Agent 目录；create 建前以不跟随软连接检查 .agentos/agents/<name> 与 memory/<name>/（任一已存在含软连接/断链软连接或既有条目 → 拒绝，非零退出 + 打印与扩展阶段 POST /api/v1/agents 同一文案；两者均不存在 → 允许建）；delete 物理删除整个 Agent 目录与 memory/<name>/ 整棵树（记忆随删，不保留；重建同名即全新，不继承），与扩展阶段 DELETE /api/v1/agents/{name} 同语义。
provider list
tool list
session list / session show           # 会话可查性：list 按 last_active_at 倒序取前 N（cnt 缺省 100），每项 session_id、last_active_at、messages 首条预览（无 messages 空串）；show --session-id=<SID> 返回 7 项元数据 + messages 全量（与 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` 的 GET /api/v1/sessions/{id} 同口径）
```

每个子命令一个 `@Command` 类。不需要 Spring 上下文的命令（`init`、`status`、`profile list`/`create`/`show`/`delete`，共 6 个，均为纯文件/配置读取）直接走文件操作启动快（其中 `profile list` 与 `status` 枚举 `.agentos/agents/` 时按不跟随软连接判定，跳过软连接条目不列出、不计入有效 Agent，并静默忽略非软连接的普通文件如 `.DS_Store`/`.gitkeep`；`profile show <name>` 目标为软连接含断链时拒绝读取、非零退出并报软连接原因，与 `8.2 Profile 配置` 的 (1) 启动扫描同口径；`profile create` 以不跟随软连接方式检查 `.agentos/agents/<name>` 与 `memory/<name>`，遇已存在软连接含断链软连接或既有条目时拒绝创建、非零退出并明确报原因）；需要 Spring 上下文的命令（`chat`、`serve`、`gateway`、`provider list`、`tool list`、`session list`、`session show`，共 7 个）按运行形态分两档启动（本节「装配」指将 Bean 注册进 Spring 容器，「启动」指拉起 Spring 上下文，仅 `serve` / `gateway` 另含嵌入式 HTTP 服务器）：`serve`、`gateway` 以 Servlet Web 上下文启动并同界装配 `agentos-web` 与 `AgentScheduler`；`chat` 与四个只读命令（`provider list`、`tool list`、`session list`、`session show`）以非 Web 核心 Spring 上下文（`WebApplicationType.NONE`）启动，不装配 `AgentScheduler` 与 `agentos-web`，启动扫描在这些进程里不注册调度句柄（`chat` 与 `serve` 同跑不会触发钟推双触发）——provider list 经 core 的 `ProviderCatalog` 接口取数（Provider 元数据由 `ProviderService` 装配，见 `3.1 模块组成`；与 `10. 项目工程结构` 规则 6 同口径）、tool list 经 `agentos-core` 的 `ToolCatalog` 接口取数、走列表方法（实例全量；内置 Tool 以 Bean 注册，见 `6.6 ToolRegistry`）、session list/show 经 core 的 `SessionManager`（底层 `SessionStore`）取数（读 SQLite 会话数据）；两类合计 13，与上方命令清单一致（2026-09-30 Q5（启动分类）裁决；provider list 后经模块依赖方向裁决（2026-10-14）改经 `ProviderCatalog` 接口取数、移入需 Spring 组，分组数字由 7/6 调整为 6/7）。

> **`profile delete` 的生效边界：** 本命令是短命进程内的文件操作，**不跨进程生效**——它不注销其它进程里的定时句柄、不移出其它进程的内存索引。已在运行的 `serve` / `gateway` 实例中，被删 Agent 在内存中仍在册、其定时句柄仍在，但 Agent 目录已在文件系统物理删除，后续 cron 仍会到点触发；触发时由 `AgentScheduler` 触发入口按 `8.2 Profile 配置` 的 (2) 双判据判定，因目录已不存在而命中并跳过本次执行（不创建会话、不起轮、不写 `task_executions`、不更新 `scheduled_tasks` 运行字段，仅在进程日志记 WARN；删除瞬间已在飞的轮仍按 `8.2 Profile 配置` 的 (2) 与 `8.5 定时任务（第三种触发源）` 的 (2) 中止收尾）。两条删除路径的触发面差异：扩展阶段 `DELETE /api/v1/agents/{name}` 的第 ① 步注销定时在第 ② 步删除目录之前执行，删后不再有新触发；CLI `profile delete` 不跨进程、句柄仍在，删后仍会有新触发且每次按入口跳过。核心阶段无目录实时监听，上述句柄残留至重启；扩展阶段由 `WorkspaceWatcher` 观察目录删除事件后注销（见 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``）。要让运行中的实例立即注销该句柄，走扩展阶段 `DELETE /api/v1/agents/{name}` 或重启该实例。

> **删除前警告与已知缺口：** CLI 动手前打印一行不可逆警告（不算二次确认）：正在删除 Agent 目录与 `memory/<name>/` 下全部记忆档，此操作不可逆。核心阶段两条路（CLI `profile delete` 与扩展阶段 `DELETE /api/v1/agents/{name}`）均无二次确认，是已知缺口，扩展阶段随操作确认 / 权限 / 快照三件套统一补。记忆档随删的理由：Agent 与其记忆档同生命周期。

> **删除失败的分档与按步幂等：** `agentos profile delete <name>` 依次执行「删 `.agentos/agents/<name>/` 目录 → 删 `memory/<name>/` 整棵树」两步，**每一步各自幂等**（目标目录或子目录已不存在即视为该步成功、继续执行下一步，不在入口因 Agent 目录不存在而短路跳过记忆档清理）：① Agent 目录与 `memory/<name>/` 均已不存在（或均删除成功）→ 幂等成功，退出码 0；② Agent 目录存在但删不掉（权限、占用等）→ 打印失败原因、明细与解决建议，退出码非零，记忆档未动，可重发；③ Agent 目录已删（或原本已不存在）、`memory/<name>/` 删除失败或删一半（此时仅文件系统侧 Agent 目录已删、`memory/<name>/` 残留；CLI 短命进程不涉及运行中实例的定时句柄与内存索引，见上方「`profile delete` 的生效边界」）→ 打印失败子目录路径、原因明细与解决建议、退出码非零，可重发补删残留记忆（重发时第 1 步见 Agent 目录已不存在即视为成功并直达第 2 步补删 `memory/<name>/`，已删子目录同理跳过）。软连接分层处置（见 `8.1 工作区初始化` 的「`.agentos/` 软连接处置约定」段）：先以 `Files.isSymbolicLink` 检查删除根目标（`.agentos/agents/<name>` 或 `.agentos/memory/<name>` 本体，须先于普通不存在判定以拦截断链软连接；仅 `Files.exists(p, LinkOption.NOFOLLOW_LINKS)` 为假时才算不存在）——若是软连接则拒绝删除，按上述第 ② / ③ 档失败处置（非零退出并打印原因为软连接、需手工处理，目标树完好不动）；合法目录内部嵌套的软连接（如 Agent 目录内合法绑定的 `skills/*` 软连接）仅删除软连接条目本身、绝不跟随删除目标实体。不加二次确认参数——误删保护不做系统级机制，依赖使用方对工作区文件的备份手段（git 跟踪 / 运维备份，见 `9.3 文件系统数据`）。

> **只读会话查询的启动代价（2026-09-30 Q5（启动分类）裁决）：** `session list` / `session show` 以完整 Spring 上下文启动，启动即创建 Provider Bean（模型连接对象）并执行 `8.8 配置与密钥加载` 的密钥基础校验——环境变量未就绪时命令直接报错退出，查一个历史会话也须先配齐 LLM API Key；`mcp-servers.yaml` 声明的 MCP server 亦随启动尝试连接（失败按 `6.4 Plugin Tool 方式二：自己写 MCP server` 跳过、不阻断）。查历史与 LLM 调用无关，此依赖是完整启动的传导副作用，核心阶段不做懒加载 Provider 规避；密钥校验分级（只读命令降为警告）放扩展阶段。`provider list` 随经 `ProviderCatalog` 接口取数归入需 Spring 组（分组 7/6→6/7），同受本条传导副作用约束。

### 8.8 配置与密钥加载

**`ConfigLoader` 模块（归 `agentos-cli`）** 负责 CLI 侧环境变量与密钥前置校验、脱敏诊断及纯文件命令配置自检；运行时 `application.yaml` 自有配置由 `agentos-core` 不可变配置对象经 `agentos-boot` 绑定、`Spring` / `Spring AI` 原生密钥与连接属性沿用框架按环境变量占位符绑定、MCP server 凭证占位符解析归 `McpClientService`（见本节「不可变配置对象规范」段与 `6.4 Plugin Tool 方式二：自己写 MCP server`）。核心阶段做基础版：密钥类凭证（API Key / Auth Token）只从环境变量读取，禁止从任何配置文件读取——密钥在磁盘上的唯一落点是仓库外脚本 `~/.agent-os-poc/script/agent-os-env.sh`（权限 600，`source` 加载；导出 schema 与新增 vendor 步骤详见 docs/design/detail/model-config.md）；写 `${环境变量名}` 占位符的配置文件只有 application.yaml 与 `mcp-servers.yaml`（`args` 与 `env` 的整项占位符），加载时从环境变量解析；`AGENT.md` frontmatter 核心阶段不解析占位符，字符串值一律按字面读取、不承载凭证，派生时不读环境变量（渠道凭证将来要在 `channels[].config` 里用占位符时，随扩展阶段的 Channel Adapter 一并设计），非敏感配置（如 base-url）直接写 application.yaml；密钥不写进命令行或日志，debug 最多输出前 5 位前缀（如 `sk-cp***`）。MCP server 子进程的环境变量用最小集（仅 `mcp-servers.yaml` 声明的 `env` 加 PATH 等运行必需项），不继承 AgentOS 进程全量环境变量——SDK 默认全量继承（追加非替换），密钥可能经 server 回显进入工具结果与审计表（`spike/008-mcp/README.md` 的 D8 决议安全发现）。环境变量按 Provider 命名：每个 Provider 一组四元组（`*_API_KEY` / `*_BASE_URL` / `*_DEFAULT_MODEL` / `*_MODEL_LIST`），现有 `OPENAI_*` / `ANTHROPIC_*` / `MINIMAX_*` / `ZHIPU_*` 并列、互不覆盖；OPENAI/ANTHROPIC 的取值可整体替换——OPENAI 与 ANTHROPIC 取 MiniMax 兼容端点，ZHIPU 为原生账号；四个 Provider 均已有密钥。配置加载时做必填项和格式的基础校验，缺失或非法时给清晰报错。完整的加密存储、密钥轮转、对接企业 KMS/Vault 放扩展阶段。单列这个模块，是因为对企业级底座，配置和密钥的加载校验是 day one 该有的，不能散落各模块无人负责。

**不可变配置对象规范（2026-12-03 裁决）。** AgentOS 全部三层配置统一以不可变值对象承载，杜绝散落的 `@Value`、可变配置 Bean 与运行期配置漂移：① **`application.yaml` 自有配置（归 `agentos-core` 的纯 Java 21 `record`，零 `Spring Boot` 注解、无 setter，由 `agentos-boot` 的 `@Configuration` 经 `Spring Boot` `Binder.get(environment)` 在启动配置绑定期统一完成构造器绑定并注入各模块；带非零/非 `false` 默认值的标量字段在 `record` 头声明为包装类型 `Integer`/`Boolean`/`Long`，嵌套 `record` 与集合字段在紧凑构造器内先将 `null` 归为默认实例/默认值/`List.of()`/`Map.of()` 再做 `List.copyOf`/`Map.copyOf` 与校验，非法值直接阻断启动并报键名；紧凑构造器保持纯净、不打 `WARN` 日志，启动期 `WARN` 统一由消费组件初始化期输出一次；全组不计入 `10. 项目工程结构` 规则 2 跨模块接口总表）**：`AgentOSTimeoutProperties`（`agentos.timeout`：`llm`/`tool`/`total`/`mcp.initialization-timeout`，四档均须正时长，`McpClientService` 负责 `tool < init` WARN，见 `7.4 关键设计点`）、`AgentOSSandboxProperties`（`agentos.sandbox`：`file.allowed-paths`/`shell.allowed-commands`/`http.allowed-domains`/`http.max-redirect`/`notify.allowed-domains`，列表去空白去重拒空条目、保留 `6.7 Sandbox 检查` 的 (2) 纯词法配置期规则不查磁盘 `toRealPath()`、`max-redirect` 限 `0..20`、`SandboxChecker` 初始化期在 notify 含裸 `*` 时记 WARN）、`AgentOSAuditProperties`（`agentos.audit`：`url-redaction` 默认 `true`，`ToolExecutor` 初始化期在关闭时记 WARN，见 `6.7 Sandbox 检查`）、`AgentOSMemoryProperties`（`agentos.memory`：`archival-max-chars` 须 ≥1 整数、默认 `20000`，见 `5.1 模块组成`；装配开关 `memory.backend` 保持既有键名与 `agentos-boot` `@ConditionalOnProperty` 校验）、`AgentOSProviderProperties`（`agentos.providers` 经 `Bindable.mapOf` 扁平绑定 `agentos.providers.<name>`：声明已启用 Provider 的非空白 `default-model` 与非空不可变 `models` 清单——支持 YAML 列表或逗号分隔 `${*_MODEL_LIST}` 逐项去空白去重、强制校验 `models.contains(defaultModel)`、`default-model` 与 `spring.ai.<provider>.chat.options.model` 同取 `${<PROVIDER>_DEFAULT_MODEL}`、`ProviderService` 启动期核对键集与 `Map<String, ChatModel>` 一致，结构上不含 `api-key` 字段，支撑 `ProviderCatalog`，见 `3.2 Provider 名到 ChatModel 的显式映射`），以及扩展阶段 `AgentOSWatcherProperties`（`agentos.watcher`：`debounce-ms` ≥1，见 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``）。② **工作区文件配置（读盘即固化为不可变对象）**：`AGENT.md` frontmatter 派生为不可变 `Profile`（其中自由映射 `channels[].config` 做递归深拷贝不可变封装并兼容内部 YAML `null` 值，换配置时经 `ProfileRegistry.register` 整对象替换不原地修改，见 `8.2 Profile 配置`）；`mcp-servers.yaml` 在启动期固化为不可变 `McpServerConfig` 集合与只读 `McpServerCatalog` 快照（`McpServerConfig.toString()` 显式省略/脱敏 `env` 值与 `args` 项，进程期不变，见 `6.4 Plugin Tool 方式二：自己写 MCP server`）。③ **框架属性与 `ConfigLoader` 分工**：`Spring` / `Spring AI` 框架原生属性（`spring.ai.*`、`spring.threads.virtual.enabled`、`server.port` 等）沿用框架自身绑定；`agentos-cli` 的 `ConfigLoader` 只负责 CLI 侧环境变量与密钥前置校验、脱敏诊断及纯文件命令配置自检，不被 `agentos-core` 或能力模块反向依赖（遵守 `10. 项目工程结构` 规则 2、6）。

---

## 9. 数据持久化

### 9.1 持久化选型说明

核心阶段选 **SQLite** 加 **Spring Data JPA** 做关系型持久化，**`MEMORY.md`** 文件加关键词检索做长期记忆（默认 Markdown 档；接口预留 `memory.backend` 切换，SQLite/Mem0 档扩展阶段补齐，见 `5. 核心能力三：Memory 三层记忆`）。

**为什么核心阶段不用向量数据库：** LanceDB 在向量加全文检索上做得好，是 Memory 自然的升级方向，但它的 Java 本地嵌入式支持还在开发中，当前 Java SDK 只支持远程的 Cloud 或 Enterprise，不符合 AgentOS 单二进制部署的定位。其他向量库（Qdrant、Chroma、Milvus）都需要外部进程，pgvector 要外部 PostgreSQL。JVector 这种纯 Java 嵌入式向量库是另一条路但成熟度待验证。

核心阶段的判断是先用 SQLite 加 `MEMORY.md` 跑通最短链路，让实现者先掌握 AgentOS 的核心机制，向量检索这种检索体验优化放扩展阶段。

**扩展阶段升级路径：**

- **方案 A：** 等 LanceDB Java 本地嵌入式 GA 后切换，保持单二进制
- **方案 B：** 接 PostgreSQL pgvector，企业部署多起一个 PG 服务，社区最成熟
- **方案 C：** 用 JVector 纯 Java 嵌入式向量索引跟 SQLite 双写，保持单二进制

具体选哪个扩展阶段决议。核心阶段 `LongTermMemoryStore` 接口已预留升级空间（`recallByKeyword` 可升级为带 `mode` 的 `recall`），切换底层不影响上层 Tool。

### 9.2 SQLite 关系型数据

通过 Spring Data JPA 集成，`application.yaml` 配置数据源指向 `.agentos/agentos.db`。

> **工程风险提示（建表与演进口径）：** 首次建表及后续新增表统一由 `hibernate.ddl-auto=update` 依据 JPA 实体创建（`update` 在 SQLite 上除逐条 `CREATE TABLE` 外，2026-10-09 实测（Spring Boot 3.5.16 + Hibernate 6.6.53.Final）：给实体加字段后启动，既有表被自动 `ALTER TABLE ADD COLUMN`，SQLite 支持该语句——自动加列真实存在但治理上禁用（口径见下句），建新表仍是 `update` 唯一放行的演进场景）。既有表的结构演进不依赖 `update` 自动迁移——实测证明 `update` 能自动加列，但治理口径定为：列变更（含加列）只走版本化手工迁移脚本、禁依赖 `update` 自动加列（SQLite `ALTER TABLE` 仅支持 ADD COLUMN / RENAME）；扩展阶段建议引入 Flyway 并将 `ddl-auto` 降为 `validate`，实体定义与迁移脚本以脚本为准。

**工程要求：** 启用 WAL 模式 + busy_timeout + `synchronous=FULL`（virtual thread 并发与"已写入数据不丢"承诺下必须：FULL 保证进程崩溃与 OS 断电均不丢已提交事务，需求依据 DemandAnalysis.md - `8.2 可靠性`"已写入的 Session 数据保证不丢"；每轮 2~4 次毫秒级 fsync，相对 60s 级 LLM 调用可忽略）；fsync 实测注记（2026-10-09，spike/009-sqlite D5）：FULL 单次提交均值 0.102 ms（Apple M4 / APFS 本地盘；实验控制局限见该 README D5 行）；消息提交节奏为**轮原子提交**（正常完成时整轮一次事务：轮首 user 消息 + 全部迭代对 + 收尾消息；异常结束零提交，处置见 `4.3 关键设计点`）；钟推每次 cron 触发创建一个新 Session（单轮会话，见 `8.5 定时任务（第三种触发源）`）；所有会话的消息行永久完整保留（`session_messages` 行表）——存储口径与 prompt 注入口径分离（注入仍按 `max-history-turns` 截断，见 `4.2 模块组成`）；审计数据在 `tool_invocations`/`llm_calls` 保留（写入失败按 `4.3 关键设计点` 的 (5) 处置，可能缺行）。SQLite 方言需显式引入 hibernate-community-dialects（org.hibernate.community.dialect.SQLiteDialect）并在 application.yaml 指定，Spring Boot 3 + Hibernate 6 对 SQLite 无官方方言；2026-10-09 实测版本组合（spike/009-sqlite D6）：Spring Boot 3.5.16 BOM 仲裁下 hibernate-community-dialects 6.6.53.Final 与 sqlite-jdbc 3.49.1.0 整体回归可用——Tests run: 17、Failures: 2（= 方言两坑的坐实断言、非回归缺陷，不得记为全绿）；WAL、busy_timeout 与 synchronous 需在 JDBC 连接层设置（连接串参数或 SQLiteConfig，经 dataSourceProperties 透传，如 jdbc:sqlite:...?journal_mode=WAL&busy_timeout=5000&synchronous=FULL；2026-10-09 实测（spike/009-sqlite D2）：三参数经连接串生效——回读 journal_mode=wal、busy_timeout=5000、synchronous=2（FULL 官方数值）；无参重开库 busy_timeout 缺省 3000（xerial 驱动缺省，非 SQLite 核心缺省 0）；拼错参数名被驱动静默忽略、无告警——参数拼写以本句为准），HikariCP 默认不透传 pragma。**存量迁移口径（同会话并发裁决，2026-09-25）**：`messages_json` 单列废除走开发库重建、不做数据搬运（`ddl-auto=update` 不删列，旧列留库不用）。

核心表七张 + 一张条件表：

1. **`sessions`**：Session 元数据
2. **`session_messages`**：会话消息行表（逐行存一条消息，字段、提交纪律与轮边界截取见下文定义）
3. **`tool_invocations`**：每次 Tool 调用记录（字段定义见 DemandAnalysis.md - `10.4 Tool Invocation（记录每次 Tool 调用）`）
4. **`llm_calls`**：每次 LLM 调用记录（字段定义见 DemandAnalysis.md - `10.5 LLM Call（记录每次 LLM 调用）`）
5. **`scheduled_tasks`**：定时任务登记信息与运行状态（第四周收尾补齐，见 `8.5 定时任务（第三种触发源）`）
6. **`task_executions`**：定时任务每次执行的历史，成功失败都记（第四周收尾补齐，见 `8.5 定时任务（第三种触发源）`）
7. **`notify_channels`**（name/type/url/description，见 ``6.8 通知推送（`NotifyTools`）``）
8. **`memory_entries`**（扩展阶段 SqliteMemoryStore 档引入时建表，核心阶段 Markdown 档不建；scope 列区分 CORE/ARCHIVAL，隔离键 `agent_id`/`user_id` 两列（或按二元组分表），扩展阶段建表时定、与 `5.1 模块组成` 隔离模型一致）

> **相对原方案的调整：** `tool_invocations` 和 `llm_calls` 在核心阶段就做写入（不一定做查询接口），因为"可审计"是 AgentOS 的差异化卖点之一，审计数据的地基应该 day one 就立起来（day one 指核心阶段交付物即含审计写入；实施顺序上随第三周 SQLite 落地，见 `13. 实施节奏（4 周）`），纯靠日志后期要做审计还得反解析返工。查询接口和审计报表放扩展阶段，但写入核心阶段就有。`scheduled_tasks`/`task_executions` 是第四周收尾把"定时任务"做成可查可管的一等公民时补的两张表，让任务状态与执行历史重启不丢（见 `8.5 定时任务（第三种触发源）`）。

#### (1) `sessions` 实体字段

| 字段 | 说明 |
| ------ | ------ |
| `session_id` | 主键，四元组 `<channel>-<user>-<profile>-<uuid>`：uuid（v4 全串）在会话创建时生成，格式属实现细节，generate 会话的 profile 段取 `nan`（见 profile_name 行括注）；对调用方是不透明串——内部三元组信息有独立列（profile_name/channel/user_id），无需解析 id |
| `profile_name` | 关联 Profile；generate 会话此列记 `nan`（保留字，规则见 `8.2 Profile 配置`），与四元组 profile 段同值镜像——不适用标记：执行时该 Agent 的 profile 尚不存在；是语义声明、不是占位（2026-10-09 Q5（generate 会话化）裁决） |
| `channel` | 接入 Channel（取值五常量：`cli` / `web` / `invoke` / `scheduler` / `generate`——这五个是会话的 channel 常量，与 `channels` 可写的枚举值是两个集合；`generate` 为扩展阶段 generate 端点的单轮会话专用，2026-10-09 Q5（generate 会话化）裁决） |
| `user_id` | 用户标识（格式 `[a-z0-9-_]{1,32}`） |
| `last_termination` | 上次结束方式：`normal` / `exhausted` / `interrupted` / `failed` / `agent_not_exist`（可空=尚未完成过一轮或终止标记写入失败或收尾写入未执行（提交后崩溃）；成功响应与单查均读回本列库值；语义见 `4.3 关键设计点`） |
| `created_at` | 创建时间 |
| `last_active_at` | 最后活跃时间 |

#### (2) `session_messages` 实体字段（同会话并发裁决，2026-09-25）

| 字段 | 说明 |
| ------ | ------ |
| `id` | 主键，INTEGER AUTOINCREMENT，全局自增=插入序；同会话按 id 排序即对话顺序（保留 AUTOINCREMENT：扩展阶段有会话删除端点，防 rowid 复用；该关键字社区方言建表不会生成——2026-10-09 实测，spike/009-sqlite D4 坑 1，且 SQLite 禁 ALTER 追加——首建后须按官方建表语法重建补齐，治理口径见「工程风险提示」段） |
| `session_id` | 所属会话（逻辑外键 → `sessions.session_id`；SQLite 默认不启用外键约束，核心阶段无删除、不产生孤儿行，扩展阶段真删除时应用层同删本表行，见 `7.3 扩展阶段补齐的端点`） |
| `payload_json` | 一条消息的 JSON 原文整段存（消息内字段集不保证恒定、不拆列；按 role 的查询走本表 `role` 投影列——2026-10-08 Q6（session_messages 加 role 列与轮边界截取读取路径）裁决） |
| `role` | 消息角色，取值 `user` / `assistant` / `tool`；payload_json 的冗余投影列（payload_json 仍是消息字段唯一来源），随消息行同事务写入，供轮边界截取定位锚点 |
| `created_at` | 写入时刻 |

索引 `(session_id, id)`，维持不变——锚点扫描发生在每轮开始时、倒序扫描深度约为最近 N-1 轮的行数，核心阶段量级下无需为 role 过滤加 `(session_id, role, id)` 复合索引（2026-10-08 Q6（session_messages 加 role 列与轮边界截取读取路径）裁决）。**提交纪律**：与 `4.3 关键设计点` 同源——**轮原子提交**，整轮一次事务：轮首 user 消息、全部迭代对（assistant 工具调用消息与该次迭代的全部工具结果）、收尾消息在循环正常完成时一次写入（单写者下事务内行 id 连续）；提交前进程崩溃、总超时、LLM 报错、轮末提交失败、Agent 被删除中止五种异常零提交，本轮全部已执行迭代不留正文、审计照留（优先以审计表为准；缺行时追溯能力下降）。**轮边界截取（prompt 注入）**：按 `role` 列定位——进行中的轮计为最近一轮，轮开始时对该会话消息行按 id 倒序扫描、过滤 role=user，库内取其余 N-1 轮（N = `max-history-turns`；N=1 时库内取零轮、跳过扫描；N>1 时数到倒数第 N-1 条 user 行即以其 id 为锚点、取 id 不小于锚点的全部行；库内 user 行不足 N-1 条时取全量——新会话库内无历史，即注入仅当前轮），当前轮消息由内存缓冲承载，执行期注入恒不超过 N 轮——不按行数 LIMIT（一轮含 user+assistant+若干工具行，按行数截会拦腰截轮）；客户端重试产生的重复 user 行计入锚点、接受。（同会话并发裁决，2026-09-25；2026-10-08 Q6（session_messages 加 role 列与轮边界截取读取路径）裁决）

#### (3) `scheduled_tasks` 实体字段（第四周收尾补齐）

| 字段 | 说明 |
| ------ | ------ |
| `task_id` | 主键，组合键 `<agent>__<schedule-id>`（agent=Agent 目录名、schedule-id=frontmatter `schedules.id`；两侧字符集约束见 `8.2 Profile 配置`。全局唯一由构造保证——agent 目录名天然唯一（一目录一 Agent）乘 Agent 内 id 唯一，不靠注册期跨 Agent 查重；2026-09-29 E1-A（修订）裁决，替代 2026-09-26 E1-A 的"裸 id 全局唯一"口径。`__` 分隔符与 `6.4 Plugin Tool 方式二：自己写 MCP server` 的 MCP 工具全名同款。task_id 对调用方为不透明寻址键、结构化归属看 `profile_name` 独立列，与 session_id 同哲学） |
| `profile_name` | 归属 Profile |
| `cron` | cron 表达式 |
| `zone` | 时区——register 时写入解析后的实际值：frontmatter 声明了 `timezone` 写声明值，未声明写缺省值（进程系统时区，见 `8.5 定时任务（第三种触发源）`）；行内自含，`GET /api/v1/schedules` 展示与排障不依赖二次解析（2026-09-30 Q6 裁决） |
| `message` | 到点发给 Agent 的消息 |
| `user` | schedules.user 快照（缺省 `default`），钟推到点触发与 `runNow` 手动立即执行触发时会话与记忆身份的来源 |
| `enabled` | 是否启用（管理台开关，默认启用；停用状态跨重启保留——register 运行字段以表为准，见 `8.5 定时任务（第三种触发源）`，2026-10-01 Q7 裁决） |
| `next_run_at` | 下次触发时刻——register 按现行 `cron` + `zone` 重算初值；此后每次执行随 `recordExecution` 留痕在同一事务内刷新（`runOnce` 到点触发与 `runNow` 手动立即执行同样覆盖，刷新口径见 `8.5 定时任务（第三种触发源）`；2026-10-03 Q2（next_run_at）裁决） |
| `last_run_at` | 上次触发时刻（含 `runOnce` 到点触发与 `runNow` 手动立即执行，随 `recordExecution` 留痕在同一事务内刷新；与 `task_executions.started_at` 执行开始时刻区分，刷新口径见 `8.5 定时任务（第三种触发源）` 的 (5)） |
| `last_status` | 上次结果 `success` / `failed`（含 `runOnce` 到点触发与 `runNow` 手动立即执行，随 `recordExecution` 留痕在同一事务内刷新，刷新口径见 `8.5 定时任务（第三种触发源）` 的 (5)） |
| `run_count` | 累计触发次数（含 `runOnce` 到点触发与 `runNow` 手动立即执行，执行成功与失败均加一，随 `recordExecution` 留痕在同一事务内刷新，刷新口径见 `8.5 定时任务（第三种触发源）` 的 (5)） |
| `updated_at` | 状态更新时间（随 `register`、`setEnabled` 与 `recordExecution` 每次表写入刷新，刷新口径见 `8.5 定时任务（第三种触发源）` 的 (5)） |

文件侧已删除任务（孤儿行）在本表原样保留、`register` 不做清洗（列表可见、不可执行、不可启停，清理挂账见 `7.3 扩展阶段补齐的端点`）；API `#15`/`#18` 响应中的 `taskRemoved` 属运行时派生字段、非本表表列（本表恒为 12 列，线上契约见 api.md - `§3.2 收尾 8 个（第四周交付）` 与 api.md - `§3.3 端点注`）。

#### (4) `task_executions` 实体字段（第四周收尾补齐）

| 字段 | 说明 |
| ------ | ------ |
| `id` | 主键，自增 |
| `task_id` | 关联 `scheduled_tasks` |
| `session_id` | 本次执行新建的会话 id（非空；覆盖 `runOnce` 到点触发与 `runNow` 手动立即执行两条触发路径，均在三道闸之后、执行之前新建单轮 Session，见 `8.5 定时任务（第三种触发源）` 的 (4)；值在建会话时确定并由调度器持有，随 `recordExecution` 在执行结束时一次写入本行，除自增主键 `id` 外本表六字段一次写齐） |
| `started_at` | 执行开始时刻（`AgentService.process` 开始运行的时刻，与 `scheduled_tasks.last_run_at` 触发时刻区分） |
| `success` | 是否成功 |
| `error_message` | 失败信息（可空） |
| `duration_ms` | 执行耗时（毫秒，自 `started_at` 执行开始时刻起算至执行结束） |

### 9.3 文件系统数据

`.agentos/` 里几类数据放文件系统不放 SQLite：Agent 目录（`AGENT.md` + 脚本 / 子指令）、Bootstrap 文件、Memory（`MEMORY.md`）、MCP 配置、日志。文件系统的优势是用户可以直接编辑、git 跟踪、备份。Agent 目录和 Bootstrap 这种用户主动维护的数据放文件系统比放数据库友好。选址判据按数据形态（不包括日志）分三类：① 运行期由系统或管理 API 写入并维护状态的数据进 SQLite，数据库是其状态真相源（如会话 sessions、执行流水 task_executions，以及经 API 增删改查的 notify_channels、动态维护启停与下次时刻的 scheduled_tasks）；② 用户预先手写、git 跟踪、运行期系统只读载入的定义与配置数据放文件系统，文件是其唯一定义真相源（如 Agent 目录、Bootstrap、MCP 配置；经 API 如 GET /api/v1/profiles 暴露仅作为只读视图，不改变其文件选址）；③ 有单独明确指定的按其指定为准（特例优先）——审计表 tool_invocations/llm_calls 依「审计 day one 落库」原则（AiProgrammingGuide.md - ``3.2 `/speckit.constitution`：写 AgentOS 项目宪章`` 原则六）进 SQLite；记忆档 MEMORY.md 虽由 Agent 运行期写入，但核心阶段按 Markdown 文件形态追加维护（见 ``5.2 MEMORY.md 文件设计（默认后端 `MarkdownMemoryStore`）``）。备注：以上选址以核心阶段单实例部署为前提；多实例部署的共享存储与分布式协调属扩展阶段范围（多实例并发控制见 `5.1 模块组成` 的 (4) 并发写保护与写入语义 小节 与 `8.5 定时任务（第三种触发源）` 的 (2) 并发控制 小节，集群化方向见 DemandAnalysis.md - `6.4 治理和运维层`），届时另行设计。

---

## 10. 项目工程结构

AgentOS 是 Maven 多模块项目，由 9 个模块组成（模块源码目录位于仓库 `agentos/` 下；聚合 pom 与 Maven wrapper 留在仓库根，构建命令仍在仓库根执行）：

| 模块名 | 职责 |
| -------- | ------ |
| `agentos-core` | 核心抽象和接口：`AgentOSTool` 接口、`Session`、`SessionManager`（会话存取门面，定义见 `5.1 模块组成`）、`SessionStore` 接口（会话存取契约，只由 `SessionManager` 使用——写：`create(...)` 插入 `sessions` 行（一次写全 `session_id`、channel / user / profile 三元组、`created_at`、`last_active_at`，`last_termination` 留 NULL）、`commitRound` 轮原子提交、`finishRound` 一条 UPDATE 同写 `last_termination` 与 `last_active_at`（并发下后写覆盖先写，终态取最后完成者；以成功写入为准，写入失败留旧值（见 `4.3 关键设计点` 的 (5)））；读：单查、按 `last_active_at` 倒序的会话列表与 messages 首条预览、`loadRecentRounds` 取最近 n 个 user 锚点轮次的消息行，按 id 升序返回（调用方传 `maxHistoryTurns - 1`；n = 0 不查库、返回空；锚点行取 id ≥ 锚点的全部行，含锚点；库内不足 n 轮返回现有全部（见 `9.2 SQLite 关系型数据` 的 (2)）；配置校验保证 `max-history-turns` ≥ 1，调用方传入的 n ≥ 0）——`SessionManager` 的持久化经依赖倒置落地：JPA 实现 `JpaSessionStore` 落 `agentos-storage`、第一周内存实现随契约放 core，样板同 `ScheduledTaskStore`）（2026-11-11 复核：维持 `create(...)` 省略号；参数形态属实施细节，不在设计文档展开。）、`ChannelAdapter` 接口（入站消息渠道扩展点——"什么触发 Agent 开始跑"，每个 Channel 一个下游模块、`agentos-channel-cli` 是第一个，见 `8.4 Channel 接入`；与出站 `NotifyChannelAdapter` 归 `agentos-tool` 形成分工：机制契约归 core、单能力实现细节归能力模块）、`Profile`、`ContextLoader`、`AgentLoader`（扫 `.agentos/agents/`、`deriveProfile`）、`ReActLoop`、`PromptBuilder`（经 `LongTermMemoryView` 接口读长期记忆注入）、`ToolExecutor`（经审计接口写 `tool_invocations`）、`AgentService`、`AgentScheduler`（`registerProfile`/`unregisterProfile`/`runNow`/`isTaskDefined` + `scheduledTasks` 句柄表，内部方法 `runOnce`，在飞与并发规则见 `8.5 定时任务（第三种触发源）`；定时触发）、`RunNowResult`（JDK 21 `sealed interface`，`runNow` 的三态返回类型，分支 `Accepted(String sessionId)` / `Busy` / `NotFound`，仅受理分支携带非空 `sessionId`，不含 HTTP 语义与 JSON 注解）、`ProfileRegistry`（`register`/`remove`/`exists`/`get` 四个运行时方法与只读取数方法 `list()`，纯内存索引，幂等语义与读写调用边界见 `8.2 Profile 配置`）、`AgentExistenceChecker`（只读双判据与目录存在性校验组件：底层经 `Files.readAttributes(..., NOFOLLOW_LINKS)` 返回 `PRESENT`/`ABSENT`/`INDETERMINATE` 三态不吞 `IOException`，提供 `check(name)` 与 `checkAgentDir(name)` 供 `agentos-web` `#1`/`#2`/`#5`/`#7`、`ReActLoop` 步边界与 `AgentScheduler` 共用，见 `8.2 Profile 配置`，不计入规则 2 跨模块接口总表）、不可变配置对象组（`AgentOSTimeoutProperties`、`AgentOSSandboxProperties`、`AgentOSAuditProperties`、`AgentOSMemoryProperties`、`AgentOSProviderProperties`，扩展阶段 `AgentOSWatcherProperties`——全为纯 Java 21 `record` 不可变值对象、零框架注解，由 `agentos-boot` 经 `Spring Boot` `Binder` 构造器绑定并在启动配置绑定期统一校验、各模块按需注入，见 `8.8 配置与密钥加载`，不计入规则 2 跨模块接口总表）、封闭渠道枚举（frontmatter `channels` 的允许集合，核心阶段取值只有 `cli`，枚举值随适配代码加，见 `8.2 Profile 配置`，不计入规则 2 跨模块接口总表）、`ScheduledTaskStore`（定时任务状态契约，`8.5 定时任务（第三种触发源）`）、`AsyncContextBridge`（扩展阶段，`ProfileContext` 的跨线程传递件——契约与实现都围绕该 ThreadLocal，与 `ProfileContext` 同模块，见 `4.2 模块组成`）、`WorkspaceWatcher`（扩展阶段，Agent 目录变更监听——与 `AgentLifecycleService` 是同一条注册链路的两个入口，见 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``）、`AgentLifecycleService`（扩展阶段，编排"定义一个 Agent（Agent 目录落盘 + 派生 Profile + 注册 + Scheduler）"）、审计接口（`tool_invocations` / `llm_calls` 写入契约；2026-10-15 追加拍板：拆为两个接口，与 storage 侧 `ToolInvocationRepository` / `LlmCallRepository` 两仓储一一对应）、`NotifyChannelStore`（通知渠道注册表存取接口：查找返回 `Optional<NotifyChannel>`，未命中返回空 `Optional`，IO 与存储异常向上抛——非受检运行时异常，接口不声明受检 `IOException`）、`NotifyChannel`（通知渠道记录，字段 `{name, type, url, description}`；`description` 为可空 `String`，其余字段非空）、`LongTermMemoryView`（长期记忆注入读接口；`MemoryService` 在 core 侧的投影）、`LongTermMemoryStore`（长期记忆后端接口，三档实现分归 storage 与 memory 行）、`ToolCatalog`（Tool 查找与列表契约：查找返回 `Optional<AgentOSTool>`、按当前 Profile 子集现算，列表返回 `ToolDescriptor` 清单；`ToolRegistry` 在 `agentos-tool` 模块实现它，见「`agentos-tool`」行）、`ToolDescriptor`（Tool 描述符，字段 `name` / `description` / `source` / `sourceName`）、`ToolSource`（来源枚举，`BUILTIN` / `BEAN` / `MCP`）、`ProviderCatalog`（Provider 元数据读契约，`ProviderService` 在 `agentos-provider` 模块实现它，见「`agentos-provider`」行）、`McpServerCatalog`（MCP server 名单读契约，恰一个方法 `exists(String serverName)`，供 `AgentLoader` 的 server 名存在性校验取数；`McpClientService` 在 `agentos-tool` 模块实现并固化只读快照，规则见 `6.4 Plugin Tool 方式二：自己写 MCP server`）、LLM 调用接口（core 内发起每次模型调用的契约；类名实施期定，`ProviderService` 实现，见 provider 行）、`SandboxCheck`（Sandbox 检查接口：执行前白名单校验契约，签名 `check(action, target)`，void + 抛异常同步调用，`SandboxChecker` 在 tool 模块实现该接口，见 tool 行）、`SandboxAction`、`SandboxViolationException`、`ActionType`（Sandbox 检查的动作模型、违例异常与动作类型枚举，随 `SandboxCheck` 契约同放 core）、`NotifyChannelResolveException`（通知渠道申报期解析异常，继承 `RuntimeException`、不受检，`sandboxActions` 与 `execute` 的签名不变；只带 `boolean retryable` 与 message；抛出点唯一为 `NotifyTools.sandboxActions`，`execute` 永不抛它）、`ParsedTarget`、`DomainKind`、`TargetParser`（URL 解析与分类；唯一 URL 解析入口，一个方法 `parse(url, base)`，首跳与逐跳共用；`parse` 得 `NAMED` / `IP_LITERAL` / `INVALID` 三态，非 URL 动作由 `ToolExecutor` 取 `notApplicable()`；`check` 只消费该结果） |
| `agentos-provider` | 核心能力一：`ProviderService`、Function Calling 适配（模型侧协议转换，见 `3.1 模块组成` (2) Function Calling 适配模块）、Provider 配置（provider name 到 `ChatModel` 显式映射）；每次 LLM 调用经 core 审计接口写 `llm_calls`（见 `3.1 模块组成`）；`ProviderService` 实现 `agentos-core` 的 `ProviderCatalog` 元数据读契约与 `agentos-core` 的 LLM 调用接口（`ReActLoop` 经此调模型）——`GET /api/v1/info` 的 providers 段、`GET /api/v1/profiles` 的缺省模型解析、`AgentLoader` 的模型清单校验与 CLI `agentos provider list` 经此取用，不含 api-key |
| `agentos-memory` | 核心能力三：`MemoryService` 统一门面（实现 core 的 `LongTermMemoryView` 接口）、`LongTermMemoryStore` 后端接口归 `agentos-core`（在 memory 与 storage 两模块均有实现类）；三档实现分家——`MarkdownMemoryStore`（默认档，文件系统后端）、`Mem0MemoryStore`（扩展阶段，外部服务后端）留本模块，`SqliteMemoryStore`（扩展阶段，关系型后端）归 storage（见 storage 行）；`MemoryTools`（`save_memory` / `recall_memory`） |
| `agentos-tool` | 核心能力四：内置 Tool（`FileTools`、`ShellTools`、`HttpTools`、`NotifyTools`）、`HttpRedirectExecutor`（显式重定向循环，返回 `RedirectResult`）、`RedirectResult`（执行器返回类型，定义见 `6.2 内置 Tool（九个）`）、`NotifySendResult`（适配器返回，七字段）、`McpClientService`、`McpToolAdapter`、`ToolRegistry`、`execute_code` Runner 接口（扩展阶段，受控执行层：在隔离环境里跑动作——与 `SandboxCheck` 校验接口同模块，"校验 + 执行"两个接口读者一处找齐，见 `6.7 Sandbox 检查`）、`NotifyChannelAdapter` 接口（`send` 返回 `NotifySendResult`） + `WebhookNotifyAdapter` 实现（三合一模块）。`ToolRegistry` 实现 `agentos-core` 的 `ToolCatalog` 查找与列表契约（三路注册通道与工具子集规则不变，见 `6.6 ToolRegistry`）；`ToolRegistry` 注册期按通道填来源；`McpClientService` 实现 `agentos-core` 的 `McpServerCatalog` 契约，读取 `mcp-servers.yaml` 时固化不可变 `McpServerConfig` 集合（`toString()` 省略/脱敏 `env` 值与 `args` 项）与只读 `McpServerCatalog` 快照、先于 `AgentLoader` 启动扫描（见 `6.4 Plugin Tool 方式二：自己写 MCP server`）；`NotifyTools` 经 core 的 `NotifyChannelStore` 接口解析注册表，不直接访问 storage；`SandboxChecker` 实现 core 的 `SandboxCheck` 接口（void + 抛异常同步调用，与 `ToolCatalog` 同模式——契约归 core、实现归能力模块，见 `6.7 Sandbox 检查`） |
| `agentos-channel-cli` | CLI Channel：`CliChannel`（`ChannelAdapter` 接口的第一个实现，接口归 `agentos-core`）、`agentos chat` 命令的实现体——Picocli 命令类与 13 个子命令的注册归 `agentos-cli`（清单见 `8.7 命令行工具`），切分即"注册在 cli、实现在本模块"。扩展阶段新增 IM Channel 各起独立模块、只依赖 `agentos-core` |
| `agentos-web` | 核心能力五：`WebServer`、8 个 `ApiController`（其中 `NotifyChannelApiController`/`ScheduleApiController` 随第四周收尾端点交付，见 `13. 实施节奏（4 周）`；`NotifyChannelApiController` 经 `agentos-core` 的 `TargetParser` + `SandboxCheck` 做注册期校验）、`GlobalExceptionHandler`、OpenAPI 文档；扩展阶段另增 `WorkspaceApiController`（工作区只读文件浏览，见 ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``）。全部 Controller 只依赖 `agentos-core` 的服务与接口（参数校验、响应包装、错误处理之外的逻辑一律委托核心层，见 `7.1 模块组成`） |
| `agentos-storage` | 持久化层：SQLite、`SessionRepository`、`SessionMessageRepository`（`session_messages` 消息行表仓储——轮原子提交的真正落点，表定义见 `9.2 SQLite 关系型数据`）、`JpaSessionStore`（`SessionStore` 接口的 JPA 实现，契约归 `agentos-core`，依赖倒置）、`ToolInvocationRepository`、`LlmCallRepository`、`JpaScheduledTaskStore`、`NotifyChannelRepository`、`MemoryEntryRepository`（扩展阶段）、两个审计接口各自的 JPA 实现（与 `ToolInvocationRepository` / `LlmCallRepository` 一一对应）、`JpaNotifyChannelStore`（core `NotifyChannelStore` 接口的 JPA 实现）、`SqliteMemoryStore`（扩展阶段，core `LongTermMemoryStore` 接口的关系型后端实现） |
| `agentos-cli` | 命令行入口：Picocli 主入口、13 个子命令、`ConfigLoader`（仅负责 CLI 侧环境变量与密钥前置校验、脱敏诊断及纯文件命令配置自检，运行时配置绑定归 `agentos-boot` 与 `agentos-core` 不可变配置对象，见 `8.8 配置与密钥加载`）；13 个子命令的 `@Command` 类与 Picocli 主入口均在本模块注册；其中 `chat` 命令的实现体（`CliChannel`）在 `agentos-channel-cli`（见 channel-cli 行）；会话查询经 core 的 `SessionManager`（底层 `SessionStore`）、tool 查询经 core 的 `ToolCatalog`、provider 查询（含 provider list）经 core 的 `ProviderCatalog`（均与 `8.7 命令行工具` 同口径，不直连 storage/tool/provider；provider list 随经接口取数移入需 Spring 组，`8.7 命令行工具` 的分组数字 7/6→6/7）。 |
| `agentos-boot` | Spring Boot 启动模块：主类、自动配置、依赖聚合。运行期后端选择（`memory.backend` 等装配开关）归本模块按配置装配：`agentos-boot` 的 `@Configuration` 内各后端 `@Bean` 方法各挂 `@ConditionalOnProperty(name = "memory.backend", havingValue = ...)` 条件装配（适配器类本身不挂条件注解），Markdown 档 `matchIfMissing = true` 缺省生效，无命中值时由本模块的显式配置校验拦截并报 `memory.backend` 非法值、进程起不来。命令维度启动分流与定时调度同界条件装配亦归本模块：由本模块启动主类调用 `agentos-cli` 暴露的 Picocli 命令树预解析目标子命令并分流启动（6 个纯文件命令直接委托 `agentos-cli` 执行、不启动 Spring 上下文；`chat` 与四个只读命令以 `WebApplicationType.NONE` 启动核心 Spring 上下文；`serve` / `gateway` 以 `WebApplicationType.SERVLET` 启动；`agentos-cli` 零反向依赖本模块，符合本节规则 6 依赖方向）；根 `@SpringBootApplication` 的组件扫描排除 `agentos-web`，`AgentScheduler` 本体不挂组件扫描注解与条件注解；由本模块专设 `@ConditionalOnWebApplication(type = Type.SERVLET)` 的 `@Configuration` 同界引入 `agentos-web`（`WebServer`、全部 `ApiController` 含 `ScheduleApiController`、`GlobalExceptionHandler`、OpenAPI）并声明 `AgentScheduler` 的 `@Bean`，调度用 `ThreadPoolTaskScheduler` 与每任务新建虚拟线程的执行器在该 `@Bean` 方法内就地构造、经构造参数传入 `AgentScheduler`、不注册独立 Bean（防止 Spring Boot 默认 `applicationTaskExecutor` 的自动配置退位，做法同 `3.2 Provider 名到 ChatModel 的显式映射` 的 (2) 对 `ChatModel` 的处理），关闭次序见 `8.5 定时任务（第三种触发源）` 的 (1)；无用户调度配置开关；`chat` 与只读命令进程不装配 `AgentScheduler` 与 `agentos-web`，由构造保证与 `ScheduleApiController` 全部四个端点同界；另负责经 `Spring Boot` `Binder` 将 `application.yaml` 绑定并预检为 `agentos-core` 全部不可变配置对象（`AgentOSTimeoutProperties` / `AgentOSSandboxProperties` / `AgentOSAuditProperties` / `AgentOSMemoryProperties` / `AgentOSProviderProperties` 及扩展阶段 `AgentOSWatcherProperties`，见 `8.8 配置与密钥加载`）、启用 `Spring Boot` `build-info` 供 `#10` 经可选 `BuildProperties` 读版本号（见 `7.1 模块组成`），并承载统一 `SmartInitializingSingleton` 启动协调器在嵌入式 Web 容器开放监听前按四步顺序驱动 `McpClientService → ToolRegistry → AgentLoader`（见 `6.6 ToolRegistry`） |

模块之间通过接口解耦，依赖方向固定为六条规则：

1. **依赖单向、不得成环**——模块之间禁止循环依赖。
2. **`agentos-core` 只被依赖、不依赖任何其它模块（契约层）**——core 需要的持久化与跨模块能力，一律经 core 内定义的接口（接口总表本次新增接口：`SessionStore` 会话存取、审计写入（拆为 `tool_invocations` / `llm_calls` 两个接口，2026-10-15 拍板拆分，与 storage 侧两仓储一一对应）、`NotifyChannelStore` 通知渠道存取、`LongTermMemoryView` 长期记忆注入读、`LongTermMemoryStore` 长期记忆后端、`ChannelAdapter` 入站 Channel、`ToolCatalog` Tool 查找与列表、`ProviderCatalog` Provider 元数据、LLM 调用接口、`SandboxCheck` Sandbox 检查、`McpServerCatalog` MCP server 名单。既有跨模块契约不计入新增计数：`AgentOSTool`——内置 Tool、MCP 适配、`@Tool` Bean 三路实现、`ToolExecutor` 消费——与 `ScheduledTaskStore` 样板），实现在 storage 或对应能力模块——与 `ScheduledTaskStore` / `JpaScheduledTaskStore`（`8.5 定时任务（第三种触发源）`）同一模式（`PromptBuilder` 侧工具列表组装代码归 core：只依赖 core 的 `AgentOSTool` 契约，不构成 core→provider 边；ToolCallback 自适配归 agentos-tool（2026-10-15 E4 裁决）、模型侧协议转换仍归 agentos-provider，见 `10. 项目工程结构`（provider 行））。
3. **`agentos-storage` 只依赖 `agentos-core`**——关系型持久化的实体、仓储与后端适配器（含扩展阶段的 `SqliteMemoryStore`）归 storage。
4. **能力模块（`agentos-provider` / `agentos-memory` / `agentos-tool`）只依赖 `agentos-core`**，三者互不依赖；文件与外部服务型后端适配器（`MarkdownMemoryStore`、`Mem0MemoryStore`）归所属能力模块。
5. **`agentos-web` / `agentos-channel-cli` 只依赖 `agentos-core`**——扩展阶段新增的 IM Channel 模块同样只依赖 `agentos-core`（`ChannelAdapter` 契约在 core，见本表 channel-cli 行）。
6. **装配层特权与约束：装配层不被任何模块依赖**——`agentos-boot` 允许依赖任何模块（条件装配），`agentos-cli` 只依赖 `agentos-core` + `agentos-channel-cli`，会话查询经 core 的 `SessionManager`（底层 `SessionStore`）、tool 查询经 core 的 `ToolCatalog`、provider 查询（含 provider list）经 core 的 `ProviderCatalog`（均与 `8.7 命令行工具` 同口径，不直连 storage/tool/provider；provider list 随经接口取数归入需 Spring 组）。

**允许的依赖边（全表，未列出的边一律不存在）。边指编译期 Maven 模块依赖；运行时 Spring 装配（含按契约收集 Bean、agentos-boot 条件装配）与测试依赖不构成边：**

| 依赖方 | 被依赖方 | 原因 |
| --- | --- | --- |
| provider / memory / tool / storage | core | 规则 2、3：能力模块只消费 core 契约 |
| web / channel-cli / cli | core | 接入模块只经 core 契约驱动引擎：Controller 把逻辑委托核心层服务（`7.1 模块组成`），`CliChannel` 调 `AgentService.process`（`8.4 Channel 接入`） |
| cli | channel-cli | chat 命令的切分边界：13 个 Picocli 命令类在 cli 注册、chat 的实现体在 channel-cli（见本表 channel-cli 行与 `8.7 命令行工具`） |
| `agentos-boot` | 其余八模块 | 依赖聚合，自身不含能力逻辑 |

**三条历史直连需求按规则 2 归位**（都不新增模块、不改 9 模块划分）：

- core 的 `SessionManager` 落 SQLite：core 立 `SessionStore` 接口（会话落库契约），JPA 实现 `JpaSessionStore` 落 storage，第一周内存实现随契约放 core；
- memory 的 `SqliteMemoryStore`（扩展阶段）写 `memory_entries`：同样板，契约立 core、JPA 实现随 storage 的 `MemoryEntryRepository`，不构成 memory→storage 直连；
- tool 的 `NotifyTools` 按名解析 `notify_channels`：同样板，契约立 core、JPA 实现随 storage 的 `NotifyChannelRepository`，不构成 tool→storage 直连；web 的 notify-channels 与 schedules 管理端点同理经 core 契约消费，不构成 web→storage 直连。

**扩展性与接口解耦。** 扩展阶段加新 Tool 或出站通知只加新模块不改 `agentos-core`，新增入站 Channel 为加一个模块实现 `agentos-core` 的 `ChannelAdapter` 接口 + 在 `agentos-core` 封闭渠道枚举加一个值（同一次提交）——出站通知实现 `agentos-tool` 的 `NotifyChannelAdapter` 接口、新 Tool 实现 `agentos-core` 的 `AgentOSTool` 接口；扩展阶段的 IM Channel（独立进程/机器部署）调 `agentos-web` 的 Agent 接口，核心阶段 CLI Channel 与 `AgentScheduler` 同进程直调 `AgentService`——两种接入同走 `AgentService.process` 链路，审计与 Session 语义一致。

打包：

```bash
mvn clean package
```

生成 fat JAR，`java -jar` 启动，扩展阶段通过 **GraalVM Native Image** 编译成原生二进制。

---

# 第二部分：定义一个 Agent（业务能力）

## 11. 定义一个 Agent：一个目录 + Web Service

前面十章是**底座**——让任意 Agent 都能可靠运行的引擎、能力、支撑设施，本身不是某个具体的业务 Agent。这一章讲底座之上怎么真正"定义出一个业务 Agent"，以及这个动作通过哪个入口对外暴露。形态**借鉴 Anthropic Agent Skills**（目录 + 渐进式披露），但在 AgentOS 里，这样一个目录定义的是一个 **Agent**。

### 11.1 术语：一个目录 = 一个 Agent

#### (1) 底座 / Agent 两层，分清楚

这是这一章最关键的一条：

- **底座 = 系统基础能力**：Provider、ReAct、内置 Tool（`read_file`/`shell`/`http_get`/`notify`/`save_memory`…）、Memory、Sandbox、定时、Web（第 1~10 章）。所有 Agent 共享。
- **Agent = 一个目录** `.agentos/agents/<name>/`：`AGENT.md`（frontmatter = profile；正文 = 任务指令）+ 可选 `skills/` 公共 Skill 软连接、`scripts/`、`REFERENCE.md`。Agent 目录决定全部运行配置和可见资源。

#### (2) 借 Anthropic Agent Skills 的形态、但定义的是 Agent

Anthropic 把这种目录叫一个 Skill（Claude 这个大 Agent 的一项可加载能力）；我们借的是目录的**形态**，不是命名——在 AgentOS，**一个目录 = 一个 Agent**。每个 Agent 独立自足，只调用底座的系统基础能力。

> **早期宪章修订：公共实体与 Agent 绑定分离。** Skill 内容存 `.agentos/skills/<name>/`；Agent 通过自身 `skills/<name>` 下的受控相对软连接选择可见集合。软连接集合是唯一绑定真相源，不再使用 frontmatter `skills:`。公共 Skill 的增删改查沿用文件系统操作；扩展阶段若提供安装／升级／卸载入口（API 或 CLI 任一），卸载时须在入口检查引用——被引用默认拒绝并返回引用它的 Agent（覆盖手段随入口设计定）；文件直删不拦，直删后引用悬空按 `8.3 上下文加载（Bootstrap + AGENT.md 正文）` 的软连接断链降级口径处置。安装与升级语义另立事项，不在本次修订范围。（待办见 `7.3 扩展阶段补齐的端点`）

#### (3) 派生 Profile

底座（第 1~10 章的一切）都吃 `Profile`，所以 `AgentLoader.deriveProfile(agentDir)` 把 `AGENT.md` 的 frontmatter 映射成一个 `Profile`，让 Agent 目录**零改动复用整台底座**。

#### (4) 渐进式披露（收进一个 Agent 内部）

Agent 的**正文**在被触发时进 system prompt（它就是这个 Agent 的"人格 + 干什么"）；目录里的**子指令 / 参考 / 脚本不预载**（本文"子指令"指 Skill 正文与 REFERENCE 等按需读取的指令性内容），按正文指引**用底座既有能力按需取**——读子指令 / 参考用 `read_file`；在可信单机部署中，脚本可通过 `shell` 调用管理员显式白名单内的解释器。该操作以 AgentOS 进程的操作系统权限运行，不构成文件或网络隔离；不可信或多租户代码应使用未来基于容器/microVM 的 `execute_code` Runner。没有新工具、没有能力库、没有全局索引。

> **底线不变（见 AiProgrammingGuide.md - `4.6 实施过程中的协作模式` 纠偏表：Agent 目录不是 Tool，加载归 ContextLoader）**：`AGENT.md` 正文由 `ContextLoader` 注入 system prompt（与 Bootstrap 文件同层）；**一个 Agent 目录不是一个可执行 Tool**——它的子资源经底座既有的 `read_file`/`shell` 取用，不新造机制。

### 11.2 核心阶段：一个目录定义一个 Agent（文件系统）

核心阶段走文件系统，一步到位：

1. 在 `.agentos/agents/<name>/` 放一个目录：至少一份 `AGENT.md`；需要 Skill 就在 `skills/` 创建指向公共实体的相对软连接，需要脚本则放 `scripts/`。
2. 启动时 `AgentLoader` 扫 `.agentos/agents/`，对每个目录 `deriveProfile` → `ProfileRegistry.register`；仅在装配了 `AgentScheduler` 的 `serve` / `gateway` 进程中，将有 `schedules` 的交 `AgentScheduler` 注册（`chat` 与只读命令进程不装配调度器，调度侧经可选注入自动跳过、不注册句柄，装配面见 `8.6 三种运行模式` 与 `10. 项目工程结构` 的「`agentos-boot`」行）。
3. 运行时：正文与已绑定 Skill 元数据进 system prompt，Skill 正文/参考/脚本按需经 `read_file`/`shell` 取用；`ContextLoader` 每次现扫、不缓存。

配合运行时注册（``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器`` 的改造点在核心阶段就立好，供扩展阶段的 Watcher/API 调用）；核心阶段新增 Agent 仍需重启生效——AGENT.md 正文与 Skill 绑定的修改因 ContextLoader 每迭代现读而免重启。

### 11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器

业务系统 / 运营要完全通过 API 或页面管理、不摸文件系统。对外以 **Agent（一个目录）**为唯一业务资源（工作区只读浏览等管理面能力除外）。`AgentLifecycleService`（在 `7.1 模块组成` 已有的 `AgentApiController` 上扩展）：

- `POST /api/v1/agents/generate`：一句话经 LLM 生成一份 **`AGENT.md` 草稿**原样返回（不写 Agent 目录、不注册；每次调用创建单轮会话——channel=`generate`、profile_name=`nan`、user 取 `X-User-Id` 头值（缺省 `default`），会话与消息照常落库、失败零提交，与 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` 的 invoke 同款），供页面预览、修改（尤其 cron/tools 敏感项要人过一眼）（2026-10-09 Q5（generate 会话化）裁决）
- `POST /api/v1/agents`：写 Agent 目录（`AGENT.md`[+ 脚本 / 子指令]）→ `deriveProfile` → 注册。创建前以不跟随软连接方式（`Files.exists(p, LinkOption.NOFOLLOW_LINKS)`）检查 `.agentos/agents/<agent>` 与 `memory/<agent>/`：若任一已存在（含普通目录/文件、软连接或断链软连接，及 `memory/<agent>/` 存在且空 / 存在且非空）均拒绝，复用 `INVALID_ARGUMENT`，message 含原因（目标已存在、软连接或存在孤儿记忆档）、明细（残留路径与内容规模）、建议解法（手工清理软连接/既有条目或删孤儿目录后重建，或换名）；两者均不存在时允许建（与 `8.7 命令行工具` 的 `profile create` 同口径）。
- `GET /api/v1/agents` / `GET /api/v1/agents/{name}`：查询已定义的 Agent
- `PUT /api/v1/agents/{name}`：更新正文（包括其中按名引用的通知渠道）/ provider（覆写即时生效）和/或 `schedules`（变则先注销旧句柄再注册新的）；通知渠道实体通过管理台或 `/api/v1/notify-channels` 独立管理；注销/换 `schedules` 的在飞处置见 `8.5 定时任务（第三种触发源）` 的 (2) 并发控制（注销只拦未来、不拦在飞）
- `DELETE /api/v1/agents/{name}`：按「① 注销定时（`AgentScheduler.unregisterProfile`）→ ② **物理删除**整个 `.agentos/agents/<name>/` 目录 → ③ 删 `memory/<name>/` 整棵树（记忆随删、正常删除后重建即全新，见 `5.1 模块组成` 的 (7) 长期记忆隔离模型）→ ④ 移出内存索引（`ProfileRegistry.remove`）」四步顺序执行，**每一步各自幂等**（与 CLI `agentos profile delete <name>` 同语义，见 `8.7 命令行工具`）：仅当内存索引（`ProfileRegistry.exists(name)` 为假）、Agent 目录与 `memory/<name>/`（两路径均按 `Files.exists(p, LinkOption.NOFOLLOW_LINKS)` 判定，断链软连接视同存在以便进入后续删除步被 `Files.isSymbolicLink` 拦截报 500 `INTERNAL_ERROR`）三者均已不存在时返回 `404 AGENT_NOT_EXIST`；只要任一仍存在，即顺序走完四步（目标句柄、目录、子目录或索引条目已不存在的步视为成功、继续下一步），保证半途失败后重发 `DELETE` 能穿透已完成步、补齐剩余清理并最终移出索引。
- 失败分档（API / CLI 双通道 × 目录删失败 / 记忆删失败；软连接分层处置与 `8.7 命令行工具` 同口径——先以 `Files.isSymbolicLink` 检查删除根目标 `.agentos/agents/<name>` 或 `.agentos/memory/<name>` 本体，须先于不存在判定以拦截断链软连接，仅 `Files.exists(p, LinkOption.NOFOLLOW_LINKS)` 为假时才算不存在，若是软连接则拒绝删除、按对应失败分档返回 `INTERNAL_ERROR` / HTTP 500 并写明原因为软连接、目标树完好不动；合法目录内部嵌套软连接如 `skills/*` 仅删链接本身、绝不跟随删目标）：目录删失败——API 侧定时已注销、Agent 目录仍在、记忆未动、索引仍在（CLI 侧为纯文件操作，不涉定时与索引，仅 Agent 目录仍在、记忆未动，见 `8.7 命令行工具`），返回 `INTERNAL_ERROR` / HTTP 500（CLI 非零退出 + 打印原因明细与解决建议），可重发；记忆删失败——API 侧定时已注销、Agent 目录已删、`memory/<name>/` 剩一半、索引仍在（CLI 侧仅 Agent 目录已删、`memory/<name>/` 剩一半），此时因 Agent 目录已不存在，新发 `invoke` / 创建会话 / 发消息 / 查记忆在入口期即按双判据（`ProfileRegistry.exists(name)` 为假或 `.agentos/agents/<name>/` 目录不存在，见 `8.2 Profile 配置`）拒绝并返回 `404 AGENT_NOT_EXIST`、cron 不再触发，本次删除返回 `INTERNAL_ERROR` / HTTP 500（CLI 同款非零退出 + 打印），可重发（重发时前序已完成的定时注销与 Agent 目录删除均幂等视为成功，直达第 ③ 步补删残留记忆并在成功后执行第 ④ 步移出索引；已不存在的子目录同理视为删除成功、继续下一步）。
- 记忆档部分成功分档：`memory/<agent>/` 下按 `<agent>/<user>/` 分档，整棵树删除可能部分成功；残留文件保留原位、不回滚已删部分；失败返回 `INTERNAL_ERROR`（API）/ 非零退出 + 打印（CLI），打印内容含失败子目录路径、原因明细、解决建议，权限错误打印 uid / gid 与 `chmod` 建议；可重发补删残留（体例指名引用 `8.7 命令行工具` 删除失败分档）。
- `Mem0MemoryStore` 远端删除失败与本地删失败同款 `INTERNAL_ERROR`，重试即重发 DELETE，不定义自动退避与后台补偿。
- 删除窗口读写对称：读路径——记忆档缺失或剩一半时 `load` / `recall` 按空档处理（返回空、不报错），不新增中止判据，中止仍只看双判据（索引 `exists` 为假或 Agent 目录不存在）；写路径——删除窗口内 `save_memory` 写按孤儿处置（不自动补删、不报错），由新建三态检查拒建与三件套提示兜底。
- `WorkspaceWatcher` 不承担半途中删除的补偿（观察到的目录删除事件仍按注册链路注销）。
- 删除对在飞轮的影响见 `8.5 定时任务（第三种触发源）` 的 (2) 并发控制（步边界中止、写入 `agent_not_exist`）
- `POST /api/v1/agents/{name}/invoke`：已有的无状态调用端点，不变

![两条录入路径一段注册代码：API 上传 create() 与手工丢目录 WorkspaceWatcher 都汇到 register(agentDir)，deriveProfile + 注册 + 注册定时，免重启即上线](imgs/docs-agent-lifecycle.svg)

写完 Agent 目录后走的 `AgentLoader.deriveProfile → ProfileRegistry.register → AgentScheduler.registerProfile`，与启动扫描是**同一段代码**——保证"API 建的 Agent 和手工丢目录建的 Agent 行为一模一样"。`ProfileRegistry`（`register`/`remove`/`exists`/`get`）和 `AgentScheduler`（`registerProfile`/`unregisterProfile` + `scheduledTasks` 句柄表）的运行时注册方法在核心阶段就已立好，本阶段直接调（方法定义与幂等语义见 `8.2 Profile 配置`，句柄与在飞规则见 `8.5 定时任务（第三种触发源）`）；`generate` 经 core 的 LLM 调用接口（`ProviderService` 实现）调模型（并落 `llm_calls` 审计，审计行的 session_id 记本次 generate 会话 id）。

**一个目录、两条录入路径 + 实时监听。** `.agentos/agents/` 是**唯一真相源**，填充它两条路殊途同归：API 上传（校验 + 写 Agent 目录）、手工丢目录（scp/git/编辑器）。本阶段新增 `WorkspaceWatcher`（core 内一个守护线程，随 `agentos-boot` 装配启动；用 JDK `WatchService`；启动全量扫 + 之后实时监听 `.agentos/agents/` 变更），**它是统一注册入口**：任何 Agent 目录新增/改/删都调 `AgentLifecycleService.register(agentDir)`（与 API 上传写完目录后调的是**同一个方法**）或注销（按不跟随软连接判定，遇软连接条目跳过并记 ERROR、不注册，遇 `.agentos/agents/` 下非软连接的普通文件如 `.DS_Store`/`.gitkeep` 静默忽略，与 `8.2 Profile 配置` 的 (1) 启动扫描同口径）。此处「装配」指「注册装配」语义（调 `AgentLifecycleService.register`）、非 `agentos-boot` 模块——区别于 `10. 项目工程结构` 规则 6 的装配层，`WorkspaceWatcher` 本体归 `agentos-core`。对同一 Agent 目录的短时多次文件系统事件做去抖与合并：窗口内多次事件只触发一次 `AgentLifecycleService.register`；窗口时长经不可变配置对象 `AgentOSWatcherProperties`（`agentos.watcher.debounce-ms`，缺省值实施期定，单位毫秒，见 `8.8 配置与密钥加载`）给出、不硬编码。去抖是减少无谓调用的优化，不替代幂等——即使去抖漏过、同一目录双触发，仍由幂等语义（见 `8.2 Profile 配置`）保证终态一致。API 路径保持"写盘后直调注册"（保留即时反馈），不改为"只依赖 Watcher"。于是"上传即上线 = 丢目录即上线、全程免重启"。此外 `WorkspaceApiController` 提供**只读**的工作区文件浏览（`GET /api/v1/workspace/tree` 仅列 `.agentos/agents/` 下真实非软连接 Agent 目录树——不跟随软连接 Agent 目录与 `bootstrap/` 软连接，对合法 `skills/*` 软连接做有界防环展示；`GET /api/v1/workspace/file?path=` 读定义文件内容，**必做防目录穿越与软连接校验**：拒绝绝对路径与规范化前的 `..` 段，合法浏览根收窄为定义目录根集合 `{.agentos/agents/, .agentos/skills/, .agentos/bootstrap/}`——仅 `.agentos/skills/` 允许根自身为软连接再取 `toRealPath()`，`.agentos/bootstrap/` 必须先通过 `Files.isDirectory(p, LinkOption.NOFOLLOW_LINKS)` 否则拒绝纳入合法根；落入 `agents/<name>/...` 须先校验 `.agentos/agents/<name>` 非软连接，落入 `bootstrap/...` 须逐段校验无软连接；随后两侧按 `toRealPath()` 解析真实路径、按 `Path` 段前缀校验 `targetRealPath.startsWith(allowedRootRealPath)`（不做字符串前缀拼接，至少命中三根之一）并校验 `Files.isRegularFile(targetRealPath)`，明确拒绝 `agentos.db`、`memory/`、`logs/`、`mcp-servers.yaml` 等运行数据与根级文件，见 `8.1 工作区初始化`），供运维查看（核心阶段经 API/Swagger，管理台页面放扩展阶段）——浏览 Agent 目录下的 `AGENT.md`/脚本/子指令、经 `skills/` 软连接查看已绑定公共 Skill 及查看 `.agentos/bootstrap/` 引导文件。

### 11.4 为什么这几件事要打包在一起交付

单独做任何一件都拼不出"说一句话 / 调一次 API / 丢一个目录就上线一个会自动定时运行的新 Agent"这个闭环：少了目录写盘，派生不了 Profile；少了运行时注册，新 Agent 要等重启；少了定时注册，"会自己跑"是空话；少了一句话生成，运营还得手写 frontmatter。所以放在同一批一起交付，不拆开先做一半。

### 11.5 两个例子

下一章（`12.1 Demo 一：每日天气（光杆 AGENT.md）` / `12.2 Demo 二：每日科技日报（AGENT.md + 公共 Skill 绑定）`）的两个 Demo 各演一种 Agent 目录丰富度：天气 Agent 是光杆 `AGENT.md`；科技日报 Agent 绑定公共组稿 Skill，prompt 只注入元数据、正文按需读取。第三档丰富度（`AGENT.md + scripts/`）不设 Demo，以第四周最小链路手工演示验证（见 `12.3 关于 scripts/ 脚本的说明`）。

---

# 第三部分：整合与验证

## 12. 关键流程

早期按"一个 Demo 验证一个能力"拆过五个流程，现收敛为 DemandAnalysis.md - `13. 验收标准` 定义的**两个每日自动运行的端到端 Demo**：天气 = 光杆 `AGENT.md`、科技日报 = `AGENT.md` + 公共 Skill 软连接。两个 Demo 加起来覆盖全部五大核心能力加定时任务这个第三触发源。

### 12.1 Demo 一：每日天气（光杆 AGENT.md）

**场景：** 每天早上 8 点，Agent 自动查天气、生成穿搭建议，推送到企业 IM 群，不需要人工发起。

**前置条件：** 执行本 Demo 前完成以下七项。

| # | 前置 | 内容 |
|---|---|---|
| 1 | 配通知域名白名单 | `application.yaml` 的 `agentos.sandbox.notify.allowed-domains` 加入该 webhook 的 host（飞书国内站为 `open.feishu.cn`） |
| 2 | 配 Agent 名称 | `AGENT.md` frontmatter 顶层写 `name: daily-weather`，与目录名一致（不一致启动时不注册，见 `8.2 Profile 配置`） |
| 3 | 配 Agent 运行参数 | frontmatter 的 `provider` 块声明 `name: minimax`（即 `provider.name: minimax`）；`schedules` 声明 `id`、`cron`、`message` |
| 4 | 配调度时区 | `AGENT.md` frontmatter 的 `schedules.timezone` 写 `Asia/Shanghai` |
| 5 | 创建 Agent 目录 | 建 `.agentos/agents/daily-weather/` 目录（示例目录名 `daily-weather`）并写 `AGENT.md`：frontmatter 按第 2、3、4 项配好，正文内联完整 Open-Meteo 请求地址、完整 WMO 天气码表，并写明「数据来源：Open-Meteo」 |
| 6 | 重启 | 白名单改动需重启生效 |
| 7 | 注册通知渠道 | 调 `POST /api/v1/notify-channels` 注册渠道：`name=team-lark`、`type=lark`、`url` 填飞书群机器人 webhook 地址 |

**前置顺序的因果依据：** ① 白名单在进程启动时加载，注册期校验读内存配置，故必须先重启、后注册渠道；② Agent 目录必须在重启之前建好，否则 `AgentLoader` 启动扫描扫不到，该 Agent 不注册、其 `schedules` 也不交给 `AgentScheduler`，到点自动触发不会发生；③ frontmatter 的 `name`、`provider`、`schedules` 在启动扫描时派生，同样必须在重启之前写好。

`agentos.sandbox.http.allowed-domains` **不需要**加入 `api.open-meteo.com`：理由是 GET 豁免 + 无 IP 闸——GET 请求按请求方法豁免域名白名单，执行前校验里也没有 IP 闸。只有未来取消 GET 豁免时才需要加入。

**数据源：** 固定为 Open-Meteo（免 API key）。

```text
GET https://api.open-meteo.com/v1/forecast
    ?latitude=39.9042
    &longitude=116.4074
    &current=temperature_2m,apparent_temperature,weather_code
    &daily=temperature_2m_max,temperature_2m_min,weather_code
    &timezone=Asia/Shanghai
    &forecast_days=1
```

关键字段：`current.temperature_2m`、`current.apparent_temperature`（穿搭以此为准）、`current.weather_code`、`daily.temperature_2m_max[0]`、`daily.temperature_2m_min[0]`、`daily.weather_code[0]`。

数据源约束：

- 示例 `AGENT.md` 正文**内联完整 URL 与完整 WMO 天气码表**（`weather_code` 只返回数字，描述需映射），不让模型自己拼参数。
- `schedules.timezone` 与 URL 的 `timezone` 必须同为 `Asia/Shanghai`；两者缺省值分别是进程系统时区与 GMT，不同值会让"今天"错 8 小时。
- 用途边界：Open-Meteo 免费档限**非商业**用途；本 Demo 仅用于验收演示，**不作为生产数据源推荐**。
- 数据许可 CC BY 4.0，推送内容需含"数据来源：Open-Meteo"。
- 验收前先探活：用同一 URL 调一次，断言 HTTP 200；数据源不可用时 Demo 验收**延期、不判失败**。
- 示例固定北京；换城市改两个坐标即可，不引入地理编码服务。

1. `AgentScheduler` 按 `AGENT.md` frontmatter 里 `schedules` 声明的 cron 表达式到点触发（触发时刻按同一 frontmatter 的 `schedules.timezone: Asia/Shanghai` 解释，Provider 取 frontmatter 的 `provider.name: minimax`），生成一条消息，调 `AgentService.process`——每次触发创建一个新 Session（单轮会话），本次 session_id 记入 `task_executions` 行（Session 重构裁决 S1/S2，2026-09-21）；跟 `CliChannel`/`ApiController` 调用的是同一个方法，`ReActLoop` 不感知这次触发是"钟推"
2. `ReActLoop` 第一次迭代，`PromptBuilder` 通过 `ContextLoader` 组装 system prompt（`AGENT.md` 正文即这个 Agent 的指令 + Bootstrap，末尾附当前日期时间——"今天"由这一行提供）（按 `4.2 模块组成` 的五部分，此处略 Memory 注入与 Tool 列表）
3. `ProviderService` 调 MiniMax（原生腿），返回包含 `http_get` 的 Tool 调用
4. `ToolExecutor` 执行 `http_get`：`TargetParser` 判 `NAMED` + GET 免域名白名单；无 IP 闸与头检查（已接受风险）；拿到天气 JSON，并写 `tool_invocations`
5. 结果追加到 Session 进入第二次迭代，MiniMax 看到天气生成穿搭建议，按 `AGENT.md` 正文指定的渠道名称调用 `notify(channel="team-lark", content="...")`；`NotifyTools` 从 SQLite 的 `notify_channels` 全局注册表解析适配器和 URL
6. `ToolExecutor` 执行 `notify`：`TargetParser` 判 `NAMED` 后校验通知域名白名单（`agentos.sandbox.notify.allowed-domains`）；`WebhookNotifyAdapter` 按渠道 `type=lark` 选飞书文本模板推送，成功后写第二条 `tool_invocations`
7. 无更多 Tool 调用，循环结束，最终响应留在这次自动触发的 Session 里

**验收要点：** 全程不需要人工触发；验收前先用同一 Open-Meteo URL 探活一次并断言 HTTP 200，数据源不可用时本次验收延期、不判失败；`http_get` GET 免域名白名单；无 IP 闸与头检查（已接受风险），`notify` 仍校验通知域名白名单（`agentos.sandbox.notify.allowed-domains`，`target.kind == NAMED` 时），两次调用都写 `tool_invocations`；`GET /api/v1/sessions/{id}` 能查到本次触发这轮会话的完整 messages（钟推单轮 Session，messages 全量返回、无物理裁剪；session_id 从 `task_executions` 执行历史取得）；`tool_invocations` 与 `llm_calls` 审计记录完整（正常路径；审计写入失败时可能缺行，见 `4.3 关键设计点` 的 (5)；设计裁决 2026-11-09），核心阶段没有审计查询端点，核对方式是直接读 `agentos.db` 的 `tool_invocations` 与 `llm_calls` 表（审计查询端点属扩展阶段）；同一个 Agent 也能通过 `agentos chat` 或 `POST /api/v1/agents/{name}/invoke` 手动补跑一次，验证"人推"和"钟推"走同一条链路。光杆 `AGENT.md`、不带子指令 / 脚本。

涉及能力一（Provider）+ 能力二（ReAct）+ 能力四（内置 HTTP Tool + `NotifyTools` + Sandbox）+ 定时任务（`AgentScheduler`）+ 能力五（Session 查询兜底）。

### 12.2 Demo 二：每日科技日报（AGENT.md + 公共 Skill 绑定）

**场景：** 每天早上 9 点，Agent 自动汇总当日科技新闻并推送，日报内容会体现用户之前提过的关注方向。业务方全程不写 Java 代码。

**前置条件：** 执行本 Demo 前完成以下九项。

| # | 前置 | 内容 |
|---|---|---|
| 1 | 配通知域名白名单 | `agentos.sandbox.notify.allowed-domains` 含该 webhook 的 host |
| 2 | 配文件白名单 | `agentos.sandbox.file.allowed-paths` 配 `<进程工作目录>` 解析后的实际绝对路径加 `/.agentos/skills/**`（占位符须替换为部署环境的绝对路径，如 `/opt/app/.agentos/skills/**`；配置期要求绝对路径，相对写法拒配；`**` 覆盖 `skills/` 下全部子路径（以 `.` 开头的段按 `6.7 Sandbox 检查` 的匹配期第 ⑥ 条排除），供 `read_file` 经软连接读 Skill 正文——`checkFilePath` 用 `toRealPath()` 按真实路径校验）；Agent 自己的目录读路径由「当前 Agent 目录隐式放行」覆盖、无需配置（写路径仍需白名单，见 `6.7 Sandbox 检查`） |
| 3 | 配 MCP server | `.agentos/mcp-servers.yaml` 声明新闻聚合 server（每条含 `name`、`transport`、`command`、`env`，可选 `args`；字段规则见 `6.4 Plugin Tool 方式二：自己写 MCP server`） |
| 4 | 公共 Skill 实体 | `.agentos/skills/digest-format/SKILL.md` 存在 |
| 5 | 创建 Agent 目录（并写 `AGENT.md`） | 创建 `.agentos/agents/daily-tech-digest/` 目录并写入 `AGENT.md`：frontmatter 顶层写 `name: daily-tech-digest`，与目录名一致（不一致启动时不注册，见 `8.2 Profile 配置`）；`provider` 块声明 `name: minimax`（即 `provider.name: minimax`，与 Demo 一同源）；`mcp-servers` 列出第 3 项声明的 server 名（声明的 server 其全部工具整组进入该 Agent 的工具子集）；`schedules` 按场景配每日 9 点触发，含 `id`、`cron`、`message`、`timezone`（写 `Asia/Shanghai`）、`user`（与偏好用户一致，钟推才能读到同一记忆档）；正文明确要求把本条偏好写入核心区（`scope=CORE`） |
| 6 | 建软连接 | `.agentos/agents/daily-tech-digest/skills/digest-format` 指向第 4 项的公共实体 |
| 7 | 重启 | 白名单与 MCP 配置改动需重启生效 |
| 8 | 注册通知渠道 | 注册 Demo 用的渠道（经 `/api/v1/notify-channels`，注册期校验见 ``6.8 通知推送（`NotifyTools`）``） |
| 9 | 预置偏好记忆 | 由模型经 `save_memory`（人推补跑）把用户偏好（本 Demo 为"更关注 AI 和芯片方向"）写入 `<daily-tech-digest, 用户>` 档的核心区（默认 Markdown 档；SQLite 档则入 `memory_entries` 表 `scope=CORE` 分区），须在首次到点触发前完成，否则日报体现不出偏好 |

**顺序因果（前置表为何如此排序）：** ① 白名单在进程启动时加载，注册期校验读内存配置，故必须先重启（第 7 项）、后注册渠道（第 8 项）；② Agent 目录（第 5 项）与 `skills/` 软连接（第 6 项）必须在重启之前建好，否则启动扫描扫不到该目录、该 Agent 不注册，且每轮装配 prompt 时扫不到已绑定的 Skill；③ MCP server 在启动时连接（第 3 项须早于第 7 项），其工具随该 Agent 注册后才进入工具子集，配置改动需重启生效。

1. 按前置条件表第 5、6 项已创建的 `AGENT.md` 与 `skills/digest-format` 相对软连接在本步生效
2. 前置条件表第 9 项的偏好已写入 `<daily-tech-digest, 用户>` 档的核心区；`schedules.user` 与该用户一致，钟推与该用户读写同一档
3. 到点后 system prompt 注入 `AGENT.md` 正文、Bootstrap、记忆、Skill 元数据，以及 digest-format 的 name/description/本地绝对路径，末尾附当前日期时间（按 `4.2 模块组成` 的五部分，此处略对话历史与 Tool 列表）；组稿规范正文不预载
4. LLM 根据描述命中该 Skill，调用 `read_file("<agent绝对路径>/skills/digest-format/SKILL.md")`，正文此时才作为工具结果进入上下文
5. LLM 调新闻 MCP 工具拉当日科技新闻（MCP 工具以 `<server 名>__<工具名>` 全名出现在工具列表，`McpToolAdapter` 按映射转发）；**正式验收必须走 MCP**，`http_get` 仅保留为开发期演练路径、不计入 MCP 验收项。因为看到记忆里的偏好，组稿时自然侧重 AI 和芯片方向——AgentOS 不解析任务步骤
6. LLM 调内置 `notify(content="...", channel="<AGENT.md 正文指定的渠道名>")` 推送（channel 必填，见 ``6.8 通知推送（`NotifyTools`）``），`ToolExecutor` 写 `tool_invocations`

本条仅适用于本 Demo 的这一条偏好。其余记忆的 `scope` 选择按 `5.1 模块组成` 原口径，不新增通用核心区判定准则。

**验收要点：** prompt 只有 Skill 元数据、没有正文；`tool_invocations` 有对 Agent 本地软连接路径的 `read_file`；MCP 工具调用在 `tool_invocations` 有记录，且工具名为 `<server 名>__<工具名>` 全名；`tool_invocations` 与 `llm_calls` 审计记录完整（正常路径；审计写入失败时可能缺行，见 `4.3 关键设计点` 的 (5)；设计裁决 2026-11-09），核心阶段没有审计查询端点，核对方式是直接读 `agentos.db` 的 `tool_invocations` 与 `llm_calls` 表（审计查询端点属扩展阶段）；未绑定 Skill 不可见——验收方式：用第二个未绑定 `digest-format` 的 Agent 触发同一任务，其 system prompt 中不含该 Skill 的 name、description 与路径元数据（Tool 列表本来就不含 Skill，不能作为判据）；日报体现记忆偏好，偏好写在核心区、核心区不参与截断，验收动作：记忆档的核心记忆分区含该偏好条目。

涉及 Agent 目录子指令（`read_file` 按需读）+ 能力四方式二（MCP）+ 内置 `NotifyTools` + 能力三（Memory）+ 定时任务。

### 12.3 关于 scripts/ 脚本的说明

`AGENT.md + scripts/` 这种更丰富的 Agent 目录形态仍是架构支持的（`11.1 术语：一个目录 = 一个 Agent` / `11.2 核心阶段：一个目录定义一个 Agent（文件系统）`），只是不再单设验收 Demo。跑脚本分两条路径：

- **推荐路径：** 需要捆绑脚本的 Agent，把脚本封装为专用 Tool 或 MCP server（即 Plugin Tool 方式二/三）——Tool 自己定义输入参数、限制脚本的文件/网络访问范围，只把产出的 JSON 返回给模型，脚本代码本身不进上下文。核心阶段即可使用，其文件/网络边界由 Tool 作者自行约束（Plugin Tool 不经 `SandboxCheck`，见 `6.7 Sandbox 检查`）。
- **止损路径：** 通用 `shell` 调用管理员显式白名单内的解释器（Python、Bash、Node 等），仅限可信单机部署。

脚本的信任边界不变（呼应 `11.1 术语：一个目录 = 一个 Agent` 与 AiProgrammingGuide.md - `4.6 实施过程中的协作模式` 纠偏表：Agent 目录不是 Tool，加载归 ContextLoader）：通用 `shell` 调用白名单内解释器，等于授予模型 AgentOS 进程所属操作系统用户的代码执行权限。argv 直传只阻止 Shell 语法拼接，不会隔离解释器的文件或网络行为。对不可信或多租户代码，应使用未来基于容器/microVM 的 `execute_code` Runner；在此之前，只能在可信单机部署中启用解释器。

`AGENT.md + scripts/` 形态（Agent 目录第三档丰富度）不设独立验收 Demo，但在第四周收尾做一次**最小链路手工演示**（约 15 分钟）：建一个带 `scripts/` 的 Agent 目录，验证目录能加载、脚本能经推荐或止损路径调起、产出进入上下文、`tool_invocations` 有记录。

---

## 13. 实施节奏（4 周）

实施按 DemandAnalysis.md - `11. 里程碑规划` 的 4 周节奏组织，每周 3 小时，合计 12 小时。上述周次与工时是**目标值**，不是硬上限：范围不变、时间可放宽，做不完时延长实施时间、不削减范围。每周对应一组核心能力，每周末有可演示成果。

### 13.1 第一周（3 小时）：核心能力一 + 能力二（对接 LLM + ReAct 循环）

- 搭 Maven 多模块骨架（9 个模块）、`agentos init`、AGENT.md frontmatter 解析
- 装配写法不另设 spike：多 `ChatModel` Bean 注入与按 name 选择的推荐写法已由 `spike/007-react-loop` 两组实测（第二组 V5 四键并存、Bean 名确认），结论已回填 `3.2 Provider 名到 ChatModel 的显式映射`
- `ProviderService` 包装 Spring AI 官方 starter，四条腿全部跑通：`minimax` 走原生 starter `spring-ai-starter-model-minimax`、base-url 写纯主机（`spike/007-react-loop` 第二组 D5）；`openai` 走官方 starter、接 MiniMax OpenAI 兼容端点；`anthropic` 走官方 starter、接 MiniMax Anthropic 兼容端点；`zhipu` 优先官方 starter `spring-ai-starter-model-zhipuai`（属性族与 base-url 可配性本周核验），不通时回退 OpenAI 兼容显式构造（`spike/007-react-loop` 第二组 V9/D8）——四条腿以可调用为准，不以「走官方 starter」为准。四个 Provider 均已有密钥（`openai` / `anthropic` 当前仍取 MiniMax 兼容端点，`zhipu` 为原生账号）；DeepSeek/Kimi 属后续新增 Provider，凭证与环境变量命名规则详见 docs/design/detail/model-config.md；依赖坐标照 D2 清单加第二组 D5 增补引入，手动循环路径（D3）与显式映射（D4）已经 `spike/007-react-loop` 实测，结论见 `spike/007-react-loop/README.md`
- `ReActLoop` + `PromptBuilder` + `ToolExecutor`、一个内置 HTTP Tool（含 `SandboxCheck` 接口 + `SandboxChecker` 简化版：GET 豁免 + 域名白名单（第二周补齐）+ `TargetParser` 解析与分类 + 执行层重定向循环（max-redirect）；通配符匹配第二周补齐，见 `6.7 Sandbox 检查`）、`CliChannel`
- Session 内存版（第三周 Web Service 阶段加 SQLite）
- 第 1–2 周为内存版、无持久化介质，审计写入（`tool_invocations` / `llm_calls`）随第 3 周 SQLite 落地；交付物以核心阶段末态为准，逐次即时落库、不经日志中转

**可演示：** `agentos chat` 多轮对话，Agent 调 HTTP Tool 完成简单任务；`agentos provider list` 列出四个 Provider，四条腿各调通一次。

### 13.2 第二周（3 小时）：核心能力三 + 能力四（Memory + Tool）

- `MemoryService` 三层门面 + `LongTermMemoryStore` 接口及默认 `MarkdownMemoryStore` 后端（`MEMORY.md` 读写，按 `<agent>/<user>/` 分档）、`save_memory` + `recall_memory`
- `PromptBuilder` 加 Memory 注入
- 文件 Tool + Shell Tool（`SandboxChecker` 应用层白名单）、`McpClientService`（连接外部 MCP server；注册期三项校验——server 名规则（`[a-z0-9-_]`、长度 ≤24、禁含 `__`、禁以 `_` 结尾）、暴露名的 LLM 字符集与长度校验、注册时最终唯一性断言，失败一律跳过 + 记日志、不阻断启动；依赖坐标照 `spike/008-mcp/README.md` D1——经 spring-ai-mcp 传递引入 mcp 0.17.0，starter 不引入（D6）；最小行为照 D7、子进程最小 env 照 D8 安全发现，职责定义见 `6.4 Plugin Tool 方式二：自己写 MCP server`）
- `ContextLoader` 加载 `AGENT.md` 正文；每次组装 prompt 重新扫描 Agent `skills/` 下的相对软连接、校验真实目标位于公共 Skill 根，只注入 Skill frontmatter 的 name/description 与 Agent 本地绝对读取路径（断链与逃逸跳过该 Skill、不阻断组装，见 `8.3 上下文加载（Bootstrap + AGENT.md 正文）`）
- Plugin Tool 方式三 @Tool 注解 Java Bean 示例跑通（DemandAnalysis.md - `13.1 功能验收`）

**可演示：** Agent 记住偏好并后续用到，调本地文件读写、调外部 MCP server 完成跨工具任务。

### 13.3 第三周（3 小时）：核心能力五 Web Service

- `WebServer`（Spring MVC + virtual thread）、六个 `ApiController`（基础 10 个端点——会话管理四端点按 Session 重构裁决调整为 POST 创建 / GET 列表 `?cnt=<N>` / POST messages / GET 单查，`DELETE /api/v1/sessions/{id}` 归档端点移扩展阶段，总数 10 不变，见 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）`），`NotifyChannelApiController`/`ScheduleApiController` 随第四周收尾端点一起交付
- `GlobalExceptionHandler`、`ConfigLoader`（配置与密钥加载）
- Session 持久化到 SQLite（含 `tool_invocations`、`llm_calls` 写入）
- `ContextLoader` 的 Bootstrap 加载、Picocli 13 个命令补齐（新增 `session show --session-id=<SID>` 单查命令，与既有 `session list` 同批交付；命令清单见 `8.7 命令行工具`）
- springdoc OpenAPI 文档（`/swagger-ui`）

**可演示：** 外部系统通过基础 10 个 REST 端点完整调用 AgentOS，会话数据跨重启保留、可查询与续聊（Web 凭 session_id）。

### 13.4 第四周（3 小时）：多 Agent 演示 + 工程化收尾

- 多 Agent 演示：两个不同 Agent（各自目录派生不同 Profile）在同一实例并存
- 结构化日志
- `AgentScheduler` 第三触发源（`ThreadPoolTaskScheduler` + `CronTrigger`，Profile `schedules` 字段驱动）
- 收尾 8 个端点（notify-channels CRUD 4 个 + schedules 管理 4 个）及 `NotifyTools`/`WebhookNotifyAdapter`、`notify_channels`/`scheduled_tasks`/`task_executions` 表、`ScheduledTaskStore` 与 `NotifyChannelStore` 两个 core 契约、`JpaScheduledTaskStore` 与 `JpaNotifyChannelStore` 两个 storage 实现（见 ``6.8 通知推送（`NotifyTools`）`` / `8.5 定时任务（第三种触发源）` / `9.2 SQLite 关系型数据`）
- 项目主页（VitePress 或类似）
- scripts/ 最小链路手工演示（见 `12.3 关于 scripts/ 脚本的说明`）
- 跑通两个验收 Demo（`12.1 Demo 一：每日天气（光杆 AGENT.md）` / `12.2 Demo 二：每日科技日报（AGENT.md + 公共 Skill 绑定）`）
- 时间不足时不设降级顺序：范围不变、时间可放宽（做不完延长实施时间，不削减范围）

**可演示：** 多 Agent 并存可用，CLI 体验流畅，Bootstrap 影响 Agent 行为，会话数据跨重启保留、可查询与续聊（Web 凭 session_id），定时任务到点自动触发、`task_executions` 有执行记录，主页可访问，带 scripts/ 的 Agent 目录最小链路演示通过。

---

核心阶段结束后 AgentOS 1.0 是一个可演示的最小完整 AgentOS 运行时内核，五大核心能力全部跑通。之后转入开源社区维护，扩展功能（多 Channel、Memory 向量检索、情景记忆、Skill 体系、MCP server 暴露、Tool Policy、完整 Sandbox、Web Service 剩余端点（含会话数据删除/清理——原核心阶段 `DELETE /api/v1/sessions/{id}` 归档端点移入，届时语义为真删除/清理，见 `7.3 扩展阶段补齐的端点`）、Web 仪表板、SSO 和多租户、完整审计、集群高可用）以及让 AgentOS 成为真正企业级 AgentOS 的治理层由社区陆续推进。

---

## 14. 性能和可扩展性考虑

性能目标在 DemandAnalysis.md - `8. 非功能需求` 已定义。本章只论证并发与内存两类目标：目标为单节点并发 Session ≥100（DemandAnalysis.md - `8.1 性能`），按 1000（10 倍余量）论证架构可行性，非承诺值。两项延迟指标（Session 创建 P99 延迟、AgentOS 内部转发开销，验收口径与阈值见 DemandAnalysis.md - `13.2 性能验收`）不在本章论证范围，留实施期压测验证，实施安排见 AiProgrammingGuide.md - `4.5 US-5：Web Service（核心能力五）`。可扩展性部分核心阶段只做单实例论证：多实例部署、共享存储与分布式协调属扩展阶段，方向见 DemandAnalysis.md - `6.4 治理和运维层`；`9.3 文件系统数据` 的单实例前提不变。

#### (1) Java 21 virtual thread 撑高并发

`ProfileRegistry` 只持有 `Profile` 对象，不按 Agent 常驻全量 Session 列表；会话历史落 SQLite，堆内存按活跃 Session 工作集估算，内存占用极少；virtual thread 让每个并发请求跑在独立虚拟线程，OS 线程数维持几十个就够支撑几千并发（按 DemandAnalysis.md - `8.1 性能` 目标的 10 倍余量；指并发 LLM 等待，写路径受 SQLite 单写者约束，量级以压测为准），LLM 调用 IO 阻塞时 virtual thread 自动让出 OS 线程。

#### (2) 1000 个并发 Session 内存可控

1000 个 Session 平均 50KB 共 50MB 没问题（存储侧消息行随轮次永久增长、落 SQLite 的 `session_messages` 行表、不占堆内存；堆内存按活跃 Session 工作集估算，长会话全量历史在库按需读取、prompt 注入按 `max-history-turns` 截断——存储与注入两口径分离）。50KB 是**不含工具结果体积的乐观值**：核心阶段 Tool 返回结果不做体积上限（工具结果裁剪挂账未决，见 `4.3 关键设计点`），最坏估算按 `max-history-turns` 乘单结果体量上界。SQLite 写入按轮原子提交（正常完成整轮一次事务，见 `9.2 SQLite 关系型数据`）+ 审计表逐次写入触发。

#### (3) Memory 文件 IO

每次组装 prompt 读一次 `MEMORY.md`（按 `<agent>/<user>/` 分档后单档更小），文件几 KB 到几十 KB 每次读 1 到 2ms，1000 并发可接受（论证针对默认 Markdown 档；SQLite 档为查库、Mem0 档为远程调用，时延另行评估）。`MEMORY.md` 的文件本体**没有上界**：归档区截断是视图级、不回写文件，长期运行后文件会持续增长；核心阶段没有自动兜底，只能人工归档或压缩，切 `memory.backend=sqlite` 档属扩展阶段交付、届时作为正式退化路径。扩展阶段加 cache 加文件 watch。

#### (4) 启动时间

Spring Boot 在 JDK 21 下启动 2 到 4 秒（MCP server 全部可达时的值），对常驻服务没问题，对 CLI 工具太慢。任一已配置的 MCP server 不可达时，启动额外等待至 `initializationTimeout`（取 `agentos.timeout.mcp.initialization-timeout`，缺省 20s；上限为它与 `agentos.timeout.tool` 全局值的较小者，见 `7.4 关键设计点`），只读命令 `session list` / `session show` 同样承担这份等待。核心阶段 CLI 命令分两类，不需要 Spring 的直接用标准 API 操作文件，需要的才启动 Spring。扩展阶段用 GraalVM Native Image 把启动降到 100ms 以下。

---

## 15. 总结

AgentOS 技术方案核心：**JDK 21 + Spring Boot 3.x** 单体应用，自实现 ReAct 循环，基于 **Spring AI 官方 starter** 做 LLM 调用（SAA 只以 BOM 管版本；只用其 **Provider 抽象、协议转换与 `@Tool` schema 生成**，不用其自动 tool 执行），SQLite 持久化加 `MEMORY.md` 文件，Picocli 命令行。

方案围绕五大核心能力展开：

1. **能力一** 对接 LLM（Provider 抽象加显式 provider name 映射）
2. **能力二** ReAct 循环（Agent 的大脑，引擎约数十行 Java）
3. **能力三** Memory 三层记忆（`MemoryService` 统一门面：会话记忆委托 `SessionManager`、长期记忆委托 `LongTermMemoryStore`；核心阶段交付 Markdown 默认档 `MEMORY.md`（按 `<agent>/<user>/` 分档）加两个内置 Tool，向量检索放扩展，接口预留升级空间）
4. **能力四** Tool 体系（内置 9 个 Tool 加 Plugin Tool 三档接入，主推 `AGENT.md` 目录 加 MCP 零代码，`NotifyTools` 对称补上出站通知能力，核心阶段 Tool 相关三合一为一个模块）
5. **能力五** Web Service（REST API 八类操作，基础 10 + 第四周收尾 8 共 18 个端点——会话管理四端点构成按 Session 重构裁决调整为创建/列表/发消息/单查，DELETE 归档移扩展阶段，端点总数与类目数不变，见 `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）`；业务系统集成的唯一通道）

五大能力加支撑模块是**底座**（第一部分），本身不是某个具体的业务 Agent。真正定义一个业务 Agent 靠的是 Agent 目录（`AGENT.md` 正文定义做什么，frontmatter 派生 `Profile` 决定怎么跑），核心阶段手动改文件，扩展阶段是两条录入路径（API 上传与手工丢目录）汇入同一个注册入口（`WorkspaceWatcher` 实时监听手工丢目录，API 上传写盘后直调，两路都调 `AgentLifecycleService.register`）（第二部分，`11. 定义一个 Agent：一个目录 + Web Service`）——这条边界线是这版技术方案跟早期版本最大的结构性调整。

实施按 4 周组织每周 3 小时：第一周对接 LLM + ReAct，第二周 Memory + Tool，第三周 Web Service，第四周多 Agent 演示 + 定时任务 + 工程化收尾。每周末有可演示成果，第四周末跑通两个验收 Demo（每日天气、每日科技日报），覆盖五大核心能力、Skill 渐进式披露与定时任务第三触发源。

**存储选型：** 核心阶段 SQLite + `MEMORY.md` + 关键词检索跑通最短链路（MEMORY.md 默认档为核心阶段交付，按 `<agent>/<user>/` 分档；SQLite/Mem0 档见 `5. 核心能力三：Memory 三层记忆`），向量检索放扩展（LanceDB Java GA、pgvector、JVector 三选一），`LongTermMemoryStore` 接口预留升级空间。

**承接定位：** 核心阶段交付运行时内核，能力上对齐业界开源 Agent OS 基础层，企业级治理差异化在扩展阶段补齐。架构上为治理层预留扩展点（Tool Policy、多租户、审计查询、SSO 都有对应的预留位置）。

**核心理念不变：** AgentOS 五大能力扎实落地，业务方写一个 `AGENT.md` 目录 加 MCP server 就能解决业务问题，通过 Web Service 接入已有系统，不需要写 Agent 后端代码。
