# AgentOS API 线上契约

> 位置：`docs/design/detail/api.md`
> 创建：2026-09-26 · 状态：定稿（端点随第三周/第四周交付；契约测试 T1-T3 随实现交付，见 `附录 A：契约测试（T1-T3，随实现交付）`）
> 仲裁：本文件与 TechnicalSolution.md 重叠或冲突处，**以本文件为准**；TechnicalSolution.md 保留设计考虑与端点语义概要（docs/design/CLAUDE.md 冲突仲裁条，2026-09-26 批准）

## 0. 先看结论（5 条）

1. **信封统一**：全部端点返回 `{code, message, data, timestamp}`，成功与错误共用一个信封；本契约只定义 data。
2. **失败 data 三字段恒在**：所有错误响应（400/404/500/503/504）的 data 恒为 `{errorCode, sessionId, lastTermination}` 同一对象，不适用填 null、不省略键。
3. **errorCode 封闭 11 值**：机读分类字段 errorCode 取值是封闭常量集（`§4 失败路径契约（errorCode 权威归属表）` 的 11 值），集外值不允许出现。
4. **本文件与 TechnicalSolution.md 重叠处以本文件为准**；端点语义概要与设计考虑仍看 TechnicalSolution.md。
5. 机制为什么长这样（并发、终止、超时、渠道删除）看 TechnicalSolution.md 对应章节（`§5 行为语义指针（只放指针不复述）` 给出指针）。

## 1. 术语表

| 术语 | 含义 |
|------|------|
| 信封 | 统一响应包裹结构 `{code, message, data, timestamp}`，全部端点共用（TechnicalSolution.md - `7.1 模块组成`） |
| 轮 | 一次"user 发消息 → Agent 回复完成"的完整过程，可含多次工具调用 |
| 迭代 | 单次 LLM 调用加其工具结果，是 MAX_ITERATIONS 与审计计数的粒度单元（见 TechnicalSolution.md - `4.3 关键设计点` 的 (2) 消息累积与提交纪律 小节）；一轮含一至多次迭代 |
| 轮级原子穿插 | 同会话并发时，两请求的轮按提交先后整轮原子混排落库；进行中单查只见已完成轮（TechnicalSolution.md - `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` 的 2026-09-25 段、2026-10-05 轮原子提交裁决） |
| invoke | 无状态调用端点 `POST /api/v1/agents/{name}/invoke`，每次调用新建单轮会话 |
| generate | 扩展阶段端点 `POST /api/v1/agents/generate`：一句话经 LLM 生成 AGENT.md 草稿；每次调用创建单轮会话（channel=`generate`、profile_name=`nan`），草稿不写 Agent 目录、不注册（TechnicalSolution.md - ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``） |
| 钟推 | 定时触发（AgentScheduler 按 cron 自动发起），对应"人推"（CLI/HTTP 人工发起） |
| session_messages | 会话消息行表（一条消息一行），2026-09-25 裁决引入，替代原 sessions.messages_json 单列（TechnicalSolution.md - `9.2 SQLite 关系型数据`） |

## 2. 通用规则

| 规则 | 内容 |
|------|------|
| 响应信封 | 全部端点返回 `{code, message, data, timestamp}`；code 为 HTTP 风格字符串（"200"/"404"…）；本契约只定义 data |
| 请求格式 | POST/PUT 的 Content-Type 统一 `application/json` |
| JSON 键名 | 一律小驼峰（sessionId、lastTermination、nextRunAt…）；唯一例外见 `§3 端点契约` 注 3（messages 元素同构原样） |
| 可空字段策略 | 失败与成功响应的可空字段一律以 null 填充、键不省略（例：#1 新会话 lastTermination=null、#8 builtin 的 sourceName=null、#12/#13 未填的 description=null） |
| 时间字段 | 统一 ISO-8601 字符串 |
| 认证 | 无（核心阶段内网假设，TechnicalSolution.md - `7.5 核心阶段不做的部分`） |
| 用户身份 | 请求头 `X-User-Id`：格式 `[a-z0-9-_]{1,32}`、缺省 `default`、非法→400；仅适用端点 #1/#5/#7；#2（user 以会话为准）与 #17（user 以 `schedules.user` 为准）忽略该请求头，即使携带格式非法值也不返回 400 |
| 列表参数 | `cnt` 必须 ≥1；缺省 100；上限 1000（超限截断）；非数字/负数/0 → 400 |
| 空列表 | 返回 `[]`，禁 null |
| 列表口径 | 会话列表为实例级、不分用户（无认证假设下的一致选择，N1'） |
| 不收编声明 | 未映射路径的 404、方法不匹配的 405/415 为框架行为、不带信封，不在错误码集内 |

## 3. 端点契约

> 范围说明：本文件 `§3 端点契约` 的端点契约表只定稿核心阶段 18 个端点。扩展阶段端点不进入 `§3 端点契约`表：其范围清单见 TechnicalSolution.md - `7.3 扩展阶段补齐的端点`，端点路径与语义概要见 TechnicalSolution.md - ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``；两者定稿后另行补入本文件，补入之前其端点契约以 TechnicalSolution.md 对应章节为准。`§1 术语表` 与 `附录 B：裁决记录` 中涉及扩展阶段端点的条目，仅作指针与决策记录，不构成端点契约。

> **errorCode 列总注**：下列两表的 errorCode 列只列**端点特有值**。INVALID_ARGUMENT（参数类兜底：缺字段/空值/body 不可解析/cnt 非法/适用端点（#1/#5/#7）X-User-Id 非法等）与 INTERNAL_ERROR（未预期异常兜底）对**全部端点**适用、不逐行列出；各端点完整全集 = 本列 + 两个全局值。权威归属表见 `§4 失败路径契约（errorCode 权威归属表）`。

### 3.1 基础 10 个（第三周交付）

| # | 方法与路径 | 参数/Header | 请求体 | 成功 data | 数组上限 | errorCode（仅端点特有值） |
|---|-----------|------------|--------|-----------|---------|--------------------------|
| 1 | POST /api/v1/sessions | X-User-Id 可选 | `{profile}` 必填 | 7 项会话元数据 + `messages: []` | messages 恒空 | AGENT_NOT_EXIST |
| 2 | POST /api/v1/sessions/{id}/messages | 路径 {id}=sessionId；X-User-Id 忽略（user 以会话为准，非法头值亦不报 400） | `{content}` 必填 ≤32KB | `{reply, lastTermination}` | — | AGENT_NOT_EXIST、MESSAGE_TOO_LARGE、SESSION_NOT_FOUND、TOTAL_TIMEOUT、PROVIDER_FAILURE、PERSIST_FAILURE |
| 3 | GET /api/v1/sessions/{id} | 路径 {id} | 无 | 7 项元数据 + messages 全量 | messages 无上限不分页（分页在扩展阶段） | SESSION_NOT_FOUND |
| 4 | GET /api/v1/sessions?cnt=N | 查询 cnt | 无 | `[{sessionId, lastActiveAt, preview}]` | 前 N 条按 lastActiveAt 倒序；preview ≤100 字符 | — |
| 5 | POST /api/v1/agents/{name}/invoke | 路径 {name}=Agent 名；X-User-Id 可选 | `{content}` ≤32KB | `{reply, sessionId, lastTermination}` | — | AGENT_NOT_EXIST、MESSAGE_TOO_LARGE、TOTAL_TIMEOUT、PROVIDER_FAILURE、PERSIST_FAILURE |
| 6 | GET /api/v1/profiles | 无 | 无 | `[{name, description, provider, model}]`；`provider` = `provider.name`，`model` = `settings.model`、未声明时为该 Provider 的缺省模型；未声明的可空字段为 null | 全量无分页；只含已注册的 Profile，数组顺序不约定 | — |
| 7 | GET /api/v1/memory?agent=X | 查询 agent 必选；X-User-Id 可选 | 无 | `{agent, user, content}` | content = MEMORY.md 档内容一段字符串（两分区 header 随文保留；核心区全量在前、永不截断；归档区视图级截断 ≤ archival-max-chars，默认 20000 字符；TechnicalSolution.md - `5.1 模块组成`） | AGENT_NOT_EXIST |
| 8 | GET /api/v1/tools | 无 | 无 | `[{name, description, source, sourceName}]`；source ∈ {builtin, bean, mcp}；sourceName 仅 mcp 时非空（= MCP server 名） | 全量（内置 9 + 方式三 + MCP 已注册全部） | — |
| 9 | GET /api/v1/health | 无 | 无 | `{status: "UP"}` | — | — |
| 10 | GET /api/v1/info | 无 | 无 | `{version, providers: [{name, defaultModel, models[]}]}`；`version` 取自构建元数据，缺失时为 null | providers = 已启用清单（静态），`defaultModel` / `models[]` 为该 Provider 的缺省模型与可用模型清单，数组顺序不约定；**不含 api-key**（密钥红线） | — |

7 项会话元数据（JSON 键，小驼峰）：sessionId、profileName、channel、userId、createdAt、lastActiveAt、lastTermination。

### 3.2 收尾 8 个（第四周交付）

| # | 方法与路径 | 参数/Header | 请求体 | 成功 data | 数组上限 | errorCode（仅端点特有值） |
|---|-----------|------------|--------|-----------|---------|--------------------------|
| 11 | GET /api/v1/notify-channels | 无 | 无 | `[{name, type, url, description}]` | 全量 | — |
| 12 | POST /api/v1/notify-channels | 无 | `{name, type, url, description?}`（`type` 取 `lark` / `wecom` / `dingtalk` / `webhook` 四值之一；校验规则见 `§3.3 端点注` 注 8） | 创建后完整实体 | — | DUPLICATE_CHANNEL_NAME |
| 13 | PUT /api/v1/notify-channels/{name} | 路径 {name} | 同 #12（name 以路径为准不可改；校验规则见 `§3.3 端点注` 注 8） | 更新后完整实体 | — | CHANNEL_NOT_FOUND |
| 14 | DELETE /api/v1/notify-channels/{name} | 路径 {name} | 无 | null | — | CHANNEL_NOT_FOUND |
| 15 | GET /api/v1/schedules | 查询 includeRemovedTask 可选（布尔，缺省 true） | 无 | scheduled_tasks 全列 12 字段 + 运行时字段 taskRemoved（共 13 字段）：`[{taskId, profileName, cron, zone, message, user, enabled, nextRunAt, lastRunAt, lastStatus, runCount, updatedAt, taskRemoved}]`（详见 `§3.3 端点注` 注 10） | 全量（includeRemovedTask=false 时滤除已删除任务） | — |
| 16 | GET /api/v1/schedules/{id}/executions | 路径 {id}=taskId | 无（cnt 适用） | `[{id, sessionId, startedAt, success, errorMessage, durationMs, taskRemoved}]`（taskId 在路径，响应不重复；无数据时 200 + `[]`，永不 404，详见 `§3.3 端点注` 注 10） | 最近 cnt 条按 startedAt 倒序（唯一无界增长列表，必须有上限） | — |
| 17 | POST /api/v1/schedules/{id}/run | 路径 {id}；X-User-Id 忽略（user 以 `schedules.user` 为准，非法头值亦不报 400） | 无 | `{started, sessionId}`；started=true=受理执行且 sessionId 为本次执行新建的会话 id（非空）、started=false=任务正忙被跳过且 sessionId 为 null、键不省略（见 `§2 通用规则`） | — | SCHEDULE_NOT_FOUND |
| 18 | PUT /api/v1/schedules/{id} | 路径 {id} | 仅 `{enabled}` 一键（N2'） | 与 #15 单项同形的完整任务状态对象 | — | SCHEDULE_NOT_FOUND |

### 3.3 端点注

1. **（M1）** #5 对启动校验失败的 Agent 返回 404 AGENT_NOT_EXIST，message 用统一措辞（"Agent 不存在或未注册（可能是校验失败未注册，或已被删除）"），不点名区分未注册与已删除（启动校验失败的 Agent 不注册，见 TechnicalSolution.md - `8.2 Profile 配置`）。
2. **（E1-A（修订），2026-09-29）** #15-#18 的 {id} 即 taskId = `<agent>__<schedule-id>` 组合键，全局唯一由构造保证（替代 2026-09-26 原口径"裸 id 全局唯一、撞名后注册跳过"；表定义见 TechnicalSolution.md - `9.2 SQLite 关系型数据`，校验见 TechnicalSolution.md - `8.2 Profile 配置`）。
3. **（同构例外）** #3 的 messages 数组元素与存储原文（session_messages.payload_json）**同构原样返回**，键名随存储结构——存储格式由实现期消息序列化决定，本契约不另定存储格式；此为小驼峰规则的唯一例外。
4. **（M2）** #14 删除被 Agent 正文按名引用的渠道时不预警（引用检查归扩展阶段）；删除后 `notify` 调用报"渠道不存在"= 确定性失败、不可重试（TechnicalSolution.md - `4.2 模块组成` 口径）。
5. **（选型记录）** 渠道撞名返回 400 + DUPLICATE_CHANNEL_NAME 而非 409——错误码封闭集既定、机读分类由 errorCode 承载，HTTP 层保持 {400, 404, 500, 503, 504} 五值不变；后人勿当缺陷“修”成 409。
6. **（Q6，2026-09-30）** #15/#18 响应中的 `zone` = register 时解析后的实际时区：frontmatter 声明了 `timezone` 即声明值，未声明即缺省值（进程系统时区）；定义见 TechnicalSolution.md - `9.2 SQLite 关系型数据`。
7. **（Q5，2026-10-09）** #4 会话列表含 channel=`generate` 的会话、不滤（列表口径——实例级、不分用户、各触发途径不区分——对 generate 同样适用）；#3 单查此类会话时 `profileName` 字段值为 `nan`——不适用标记：执行时该 Agent 的 profile 尚不存在；`nan` 为保留字（Agent 目录名禁用，规则见 TechnicalSolution.md - `8.2 Profile 配置`），构造上不与真实 Agent 名碰撞；语义声明、非占位（定义见 TechnicalSolution.md - `9.2 SQLite 关系型数据`，2026-10-09 Q5（generate 会话化）裁决）

8. **（设计评审 P13 决议 2026-11-02）** #12/#13 的注册期校验与运行时 `notify` 共用 `TargetParser` 与 `SandboxCheck` 的 NOTIFY 动作，避免两套规则漂移；校验规则：`url` 必须是 `http` / `https`；`target.kind == NAMED`（URL 解析后目标 host 为域名形式）时必须命中 `agentos.sandbox.notify.allowed-domains`（可配裸 `*`）；`target.kind == IP_LITERAL`（IP 字面量形式）时放行；校验不通过返回 400 INVALID_ARGUMENT（归属见 `§4 失败路径契约（errorCode 权威归属表）`）。

9. **（lastTermination 读回口径，2026-11-10）** 成功响应的 `lastTermination` 取处理结束后从 `sessions` 表读回的值；`finishRound` 写入失败返回旧值（可能为 null）；`GET /api/v1/sessions/{id}` 同以库值为准；成功响应也可能为旧值或 null。（2026-11-11 复核：维持 `finishRound` 写法，判可接受取舍；api.md 的契约面是请求/响应体、参数约束与 errorCode，端点注承载设计指针是既有体例——注 8 引 `TargetParser` / `SandboxCheck`，`§4 失败路径契约（errorCode 权威归属表）` 引 `ProfileRegistry.exists`——与「端点注不为理解契约而引入设计内部方法名」的倾向有张力；若后续升版要消除，改为「收尾写入（见 TechnicalSolution.md - `4.3 关键设计点` 的 (5)）失败」即可。）

10. **（已删除任务在 #15 / #16 / #18 上的口径，2026-11-24）** ① `#15` 新增可选查询参数 `includeRemovedTask`（布尔，缺省 `true`）：`true` 保留已删除的定时任务，`false` 滤除 `taskRemoved=true` 的行（空结果返回 `[]`）；非法布尔值按 `§4 失败路径契约（errorCode 权威归属表）` 的「`INVALID_ARGUMENT`」行返回 400；该参数仅作用于 `#15`，不适用于 `#16`。② `taskRemoved` 为运行时派生布尔字段（恒在、键不省略，非 `scheduled_tasks` 表列，不适用 `§2 通用规则` 的「`可空字段策略`」行），按三项合取「无定义」判据实时判定（`AgentScheduler` 内存句柄表有该 `taskId`、对应 Agent 目录存在且非软连接（不跟随软连接）、`ProfileRegistry.get(name)` 非空且其 `schedules` 仍含该 `schedule-id`，任一不成立即 `taskRemoved=true`；目录探测失败、无法确认存在与否时不下结论，`#15` 与非空 `#16` 整条请求收口 `500 INTERNAL_ERROR`，不判为 `taskRemoved=true`，定义见 TechnicalSolution.md - `8.5 定时任务（第三种触发源）` 的 (5) 与 TechnicalSolution.md - `8.2 Profile 配置` 的 (2)）。③ `#16` 永不返回 404：无执行记录时返回 200 + `[]`，有记录时每条记录附 `taskRemoved`（`taskId` 拼错亦得 `[]`，判任务有效性用 `#17` / `#18`）。④ `#18` 保持与 `#15` 单项同形的 13 字段完整任务状态对象（`scheduled_tasks` 全列 12 字段 + 运行时字段 `taskRemoved`）；因 `#18` 对「无定义」任务一律返回 404 `SCHEDULE_NOT_FOUND`，其 200 成功响应中的 `taskRemoved` 恒为 `false`。

## 4. 失败路径契约（errorCode 权威归属表）

**统一形状**：所有错误响应（400/404/500/503/504）的 data 恒为同一对象、三字段恒在（不适用填 null，不省略键）：

```text
data = {
  errorCode:       string  必填，封闭常量集（下表 11 值）
  sessionId:       string|null  会话类失败：#2 回显路径值、#5 在飞失败（504/503/500 及 404 AGENT_NOT_EXIST 在飞中止）返回本次 id，#5 入口期拒绝（400、404 AGENT_NOT_EXIST 入口未过，以及入口期目录探测失败的 500 INTERNAL_ERROR——三者均尚未创建会话）为 null；其余 null
  lastTermination: string|null  仅 #2/#5 在飞失败（504/503/500 及 404 AGENT_NOT_EXIST 在飞中止）非空；可能为旧值（TechnicalSolution.md - `4.3 关键设计点`：终止标记写失败时留旧值）；#2/#5 入口期拒绝（含入口期目录探测失败的 500 INTERNAL_ERROR）未起轮、不写终止标记，为 null
}
```

信封分工：`code` = HTTP 传输语义；`errorCode` = 业务机读分类；`message` = 人读细节（含现场，如"总预算 300s 已到"）。

| errorCode | HTTP | 端点 | 触发条件 |
|-----------|------|------|---------|
| INVALID_ARGUMENT | 400 | 全部 | 兜底参数错：缺字段/空值/body 不可解析、cnt 非法（含 0）、渠道 type 不在四值枚举内（`lark` / `wecom` / `dingtalk` / `webhook`）、渠道 URL 非法（协议非 `http` / `https`、含 userinfo、host 为空、URL 不可解析，或 `target.kind == NAMED` 且未命中 notify 白名单）、#18 缺 enabled、适用端点（#1/#5/#7）的 X-User-Id 非法（#2 与 #17 忽略该头，不触发本错误码；message 点名具体项） |
| MESSAGE_TOO_LARGE | 400 | #2 #5 | content 超 32KB，Controller 层校验（与 X-User-Id 同层，容器层拦截会绕过信封与 errorCode，故不用；单列：可程序化截断，处置不同于普通参数错） |
| DUPLICATE_CHANNEL_NAME | 400 | #12 | 渠道名撞名（选型理由见 `§3 端点契约` 注 5） |
| AGENT_NOT_EXIST | 404 | #1 #2 #5 #7 | Agent 不存在或未注册（入口校验与在飞步边界中止共用双判据：`ProfileRegistry.exists(name)` 为假或 `.agentos/agents/<name>/` 目录不存在或本身为软连接（不跟随软连接，经 `AgentExistenceChecker` 判定），见 TechnicalSolution.md - `8.2 Profile 配置`；目录探测失败、无法确认存在与否时不归本错误码，收口 `INTERNAL_ERROR`）：不在索引（可能启动校验失败未注册，见 M1）、或运行中已被删除；message 用统一措辞（见 `§3.3 端点注` 注 1）；sessionId 与 lastTermination 口径：#2/#5 在飞中止返回 404 AGENT_NOT_EXIST 时会话已存在且该轮有终止标记写入 → sessionId 非空、lastTermination=agent_not_exist；入口期拒绝（未创建会话/未起轮、未写标记）→ lastTermination=null（#1/#5/#7 的 sessionId 亦为 null，#2 回显路径 sessionId） |
| SESSION_NOT_FOUND | 404 | #2 #3 | sessionId 不存在 |
| CHANNEL_NOT_FOUND | 404 | #13 #14 | 渠道名不存在 |
| SCHEDULE_NOT_FOUND | 404 | #17 #18 | taskId 无有效定义（三项合取「无定义」判据：内存句柄表无该 taskId，或对应 Agent 目录不存在或本身为软连接（不跟随软连接），或 `ProfileRegistry.get(name)` 为空或其 `schedules` 已无该 `schedule-id`，覆盖 taskId 拼错、Agent 未注册或目录已删、内存索引已移出与已删除任务的孤儿行，定义见 TechnicalSolution.md - `8.5 定时任务（第三种触发源）` 的 (5)）；成因不区分、只进 DEBUG 日志，message 用统一措辞（"定时任务不存在或无有效定义（可能是 taskId 拼错、对应 Agent 未注册/已删除或任务已移除）"，对齐 `§3.3 端点注` 注 1 的 M1 风格）；#17 / #18 的 Agent 侧成因均并入本错误码；目录探测失败、无法确认存在与否时不归本错误码，收口 `INTERNAL_ERROR`；失败 data 的 sessionId 与 lastTermination 均为 null |
| TOTAL_TIMEOUT | 504 | #2 #5 | 总超时打断（默认 300s）；lastTermination=interrupted |
| PROVIDER_FAILURE | 503 | #2 #5 | LLM 调用报错；lastTermination=failed |
| PERSIST_FAILURE | 500 | #2 #5 | 消息行入库提交失败（busy 超时/磁盘满，2026-09-25 裁决的提交失败终止；2026-10-05 轮原子提交裁决：整轮不留、审计照留）；lastTermination=failed（可能旧值） |
| INTERNAL_ERROR | 500 | 全部 | 未预期异常兜底（GlobalExceptionHandler 收口） |

示例响应（两个代表性场景）：

```json
{"code":"504","message":"total budget 300s reached","data":{"errorCode":"TOTAL_TIMEOUT","sessionId":"invoke-default-ops-8f3a…","lastTermination":"interrupted"},"timestamp":"2026-09-26T08:00:00Z"}
{"code":"404","message":"channel not found: team-lark","data":{"errorCode":"CHANNEL_NOT_FOUND","sessionId":null,"lastTermination":null},"timestamp":"…"}
```

## 5. 行为语义指针（只放指针不复述）

- 并发行为（同会话并发发消息）→ TechnicalSolution.md - `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` 的 2026-09-25 段（轮级原子穿插、无闸、重试残留）
- 终止语义（五类结束的统一收尾，另设第六类触发）→ TechnicalSolution.md - `4.3 关键设计点`
- 超时机制（三档计时与打断）→ TechnicalSolution.md - `7.4 关键设计点`
- 渠道删除设计考虑 → TechnicalSolution.md - ``6.8 通知推送（`NotifyTools`）``

---

## 附录 A：契约测试（T1-T3，随实现交付）

| # | 名称 | 端点 | 前置 | 断言 |
|---|------|------|------|------|
| T1 | 成功响应契约（Q2） | #5 invoke 与 #2 messages | 已注册 Agent；stub Provider 返回无工具调用响应 | HTTP 200；data 含非空 reply、lastTermination="normal"；invoke 的 data.sessionId 非空。层级：@SpringBootTest + @AutoConfigureMockMvc + stub ChatModel |
| T2 | 总超时失败形状（E3） | #5 invoke | 测试配置把 total 预算压到秒级，stub Provider 延迟超过预算 | HTTP 504；data 三字段恒在且 errorCode="TOTAL_TIMEOUT"、sessionId 非空、lastTermination="interrupted"；message 含现场文字 |
| T3 | run 忙时跳过（E2） | #17 run | 注册一个 schedules 任务；并发触发两次（或先持任务锁再调） | 忙时 200 且 data.started=false；空闲时 started=true；taskId 不存在时 404 SCHEDULE_NOT_FOUND；空闲受理时 data.sessionId 非空；忙时 data.sessionId 为 null 且键不省略 |

## 附录 B：裁决记录

| 编号 | 日期 | 内容一句话 |
|------|------|-----------|
| 并发裁决 | 2026-09-25 | 同会话并发发消息平台不设闸（轮级原子穿插）；已落 TechnicalSolution.md - `7.2 核心阶段端点（基础 10 个 + 收尾追加 8 个，共 18 个）` / DemandAnalysis.md - `5.9 Session 管理`，本文件只引用不复述 |
| Q2（reply 字段） | 2026-09-25 | 发消息与 invoke 两端点响应体必须含最终回复（reply）——原状只定义了 session_id，与 DemandAnalysis.md"同步调用"场景矛盾 |
| E1-A | 2026-09-26 | 定时任务 id（task_id）升级为全局唯一（原 DemandAnalysis.md - `5.2 定义一个 Agent：AGENT.md`"Agent 内唯一"作废；启动校验撞名跳过并记日志） |
| E1-A（修订） | 2026-09-29 | task_id 改为 `<agent>__<schedule-id>` 组合键（`__` 分隔符与 TechnicalSolution.md - `6.4 Plugin Tool 方式二：自己写 MCP server` MCP 工具全名同款）；schedule id 回归 Agent 内唯一。起因：裸 id 全局唯一迫使跨 Agent 撞名时按注册顺序"牺牲"一个合法任务，牺牲者随目录扫描顺序漂移、不可复现；组合键由构造消灭撞名。替代上条口径 |
| Q6（zone 语义） | 2026-09-30 | schedules.timezone 可选、缺省 = 进程系统时区；#15/#18 的 zone 存解析后实际值（定义 TechnicalSolution.md - `8.5 定时任务（第三种触发源）` / `9.2 SQLite 关系型数据`） |
| E2（修订） | 2026-09-26 | run 端点忙时跳过不得谎报；响应为 `{started}` 单字段（404 之外恒受理，accepted 冗余已去除） |
| E3 | 2026-09-26 | 失败路径统一：所有错误响应 data 用同一形状（三字段恒在） |
| errorCode 集 | 2026-09-26 | 机读分类字段 errorCode，取值 = 预定义字符串常量封闭集（11 值，`§4 失败路径契约（errorCode 权威归属表）`） |
| M1 | 2026-09-26 | 启动校验失败的 Agent 不注册，invoke 返回 404 点名校验原因 |
| M2 | 2026-09-26 | 通知渠道删除无引用检查：核心阶段允许删 + 写明 notify 将确定性失败；引用检查归扩展阶段 |
| M3 | 2026-09-26 | task_executions 永久增长无清理：TechnicalSolution.md - `7.3 扩展阶段补齐的端点` 扩展清单补一行 |
| M4 / M5 | 2026-09-26 | cnt 必须 ≥1（0 非法）；会话列表预览定名 preview、≤100 字符 |
| N1' / N2' | 2026-09-26 | 会话列表实例级不分用户，写明；PUT /schedules/{id} 请求体仅 enabled 一键，写明 |
| 驼峰修正 | 2026-09-26 | API JSON 键一律小驼峰；唯一例外=messages 元素同构原样（`§3 端点契约` 注 3） |
| R1/R2 批准 | 2026-09-26 | 仲裁条款入 docs/design/CLAUDE.md、导航指针入仓库根 CLAUDE.md |
| 附录 A 定稿 | 2026-09-26 | 三条契约测试 T1-T3 |
| 骨架同步 | 2026-09-26 | 3 个骨架文件契约级修正（agentos-web：ApiResponse / SessionApiController / MemoryApiController） |
| Q8①（memory content 形状） | 2026-09-26 | #7 memory 响应 content = MEMORY.md 档内容一段字符串（header 随文、归档区视图级截断 ≤ archival-max-chars）——已批准 #7 结构的显式化、非新裁决；与 MEMORY.md 一一对应，不拆 {core, archival} |
| Q5（generate 会话化） | 2026-10-09 | generate 会话化——每次调用创建单轮会话（channel=generate、profile_name=nan，nan 为 Agent 目录名保留字）；llm_calls.session_id 保持必填，DemandAnalysis.md - `10.5 LLM Call（记录每次 LLM 调用）` 零改动 |
| 单查端点前缀 | 2026-10-15 | Agent 单查端点的完整路径为 `GET /api/v1/agents/{name}`；原写法 `GET /{name}` 缺 `/api/v1/agents` 前缀（TechnicalSolution.md - ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``）；属扩展阶段端点，将来补入本文件契约表时以此路径为准 |
| errorCode 重命名与 #2 补项 | 2026-10-17 | errorCode `AGENT_NOT_FOUND` 重命名为 `AGENT_NOT_EXIST`（`§3.1 基础 10 个（第三周交付）` #1 #5 #7 与 `§3.3 端点注` 注 1 随改，`§4 失败路径契约（errorCode 权威归属表）` 的「`AGENT_NOT_EXIST`」行随改）；`§3.1 基础 10 个（第三周交付）` 的 #2（`POST /api/v1/sessions/{id}/messages`）补 `AGENT_NOT_EXIST`——多轮会话发消息时 Agent 被删除，会话行仍在故 `SESSION_NOT_FOUND` 不成立，而取 Profile 失败无对应值（TechnicalSolution.md - `4.3 关键设计点` 的 (5) 终止语义）。errorCode 封闭集仍 11 值，本次为重命名加引用面扩展、非新增值 |
| Agent 删除语义 | 2026-10-17 | `DELETE /api/v1/agents/{name}` 由「归档 `.agentos/archive/`」改为不可逆物理删除整个 Agent 目录（记忆档保留；与 CLI `agentos profile delete` 同语义；在飞轮步边界中止，定义见 TechnicalSolution.md - `8.2 Profile 配置`）；属扩展阶段端点，将来补入本文件契约表时以此语义为准 |
| 记忆档随删 | 2026-10-18 | 删除 Agent 时记忆档 `memory/<agent>/` 整棵树一并删除，重建即全新、不继承；本行作废上行 2026-10-17“记忆档保留”表述（历史行保留原文，不回改），将来 `DELETE /api/v1/agents/{name}` 补入契约表时以本行语义为准 |
| 设计评审 P13 决议 | 2026-11-02 | 通知渠道注册期校验收紧为协议与域名白名单，IP 形式与私网地址不拦，风险已接受 |
| #17 回执带 sessionId | 2026-11-23 | #17 成功 data 由 {started} 扩为 {started, sessionId}，受理时（started=true）sessionId 非空、忙时（started=false）为 null 且键不省略；建会话挪至三道闸之后、执行之前，建失败收口 500 INTERNAL_ERROR；本行作废「`E2（修订）`」行的「{started} 单字段」表述（历史行保留原文，不回改），`附录 A：契约测试（T1-T3，随实现交付）` 的「`T3`」行追加 sessionId 两条断言 |
| 定时任务「无定义」判据扩至 #18 与 Agent 侧成因并入 | 2026-11-24 | #18 对「无定义」的 taskId 回 404 SCHEDULE_NOT_FOUND 且不写表（已删除任务口径扩为「列表可见、不可执行、不可启停」）；`§4 失败路径契约（errorCode 权威归属表）` 的「`SCHEDULE_NOT_FOUND`」行触发条件改写为三项合取「无定义」判据（含 #17 的 Agent 未注册/目录已删成因），确认 `AGENT_NOT_EXIST` 端点集保持 #1 #2 #5 #7 不覆盖 #17，errorCode 封闭集仍 11 值 |
| 已删除任务在 #15 / #16 / #18 上的处置 | 2026-11-24 | #15 新增可选查询参数 includeRemovedTask（布尔，缺省 true）与每行运行时派生字段 taskRemoved（共 13 字段，非表列）；#18 保持与 #15 单项同形返回 13 字段且 200 响应 taskRemoved 恒为 false（原文不变）；#16 永不返回 404（空数据返 200 + []，有数据每行附 taskRemoved）并退出 SCHEDULE_NOT_FOUND（端点集收窄为 #17 #18），errorCode 封闭集仍 11 值；细则写入 `§3.3 端点注` 注 10 |
| `#6` / `#10` 取值口径显式化 | 2026-11-30 | `§3.1 基础 10 个（第三周交付）` 的 #6 / #10 取值口径显式化——`provider` / `model` 取值、只含已注册 Profile、`version` 取自构建元数据、#6 与 #10 数组顺序均不约定；字段集不变，非新端点 |
| `X-User-Id` 仅适用 #1/#5/#7 校验 | 2026-12-03 | 明确 `X-User-Id` 格式校验仅作用于 #1/#5/#7；#2（user 以会话为准）与 #17（user 以 `schedules.user` 为准）忽略该请求头，即使携带格式非法值也不返回 400；errorCode 封闭集仍 11 值 |
| Agent 目录软连接不跟随口径同步与目录探测失败收口 | 2026-12-03 | `§3.3 端点注` 注 10 与 `§4 失败路径契约（errorCode 权威归属表）` 的「`AGENT_NOT_EXIST`」「`SCHEDULE_NOT_FOUND`」行同步不跟随软连接判据（`.agentos/agents/<name>` 为软连接视同不存在），并明确目录探测失败（`INDETERMINATE`）不归 `AGENT_NOT_EXIST`/`SCHEDULE_NOT_FOUND` 或 `taskRemoved=true` 而收口 `INTERNAL_ERROR`；errorCode 封闭集仍 11 值 |

## 附录 C：变更记录与骨架同步挂账

- 2026-09-26 初版：全量 18 端点契约 + 失败路径契约 + 通用规则 + 契约测试 T1-T3。
- **骨架同步挂账**：第三周实现前，对 agentos-web 全部 Controller 逐条对照本文件全量核对（端点构成、请求/响应 data、错误映射）；本批已修 3 个骨架文件（ApiResponse / SessionApiController / MemoryApiController，2026-09-26），其余以实现期核对为准。
- 2026-09-28 扩面：agentos-cli 七处注释旧口径（命令数 12→13、init 生成物清单、密钥红线表述等）与 agentos-core 的 AgentLoader 启动校验清单注释（4 项→8 项）纳入同批核对；原挂账范围（agentos-web 全部 Controller）不变。
- 2026-09-29：E1-A（修订）——task_id 改组合键 `<agent>__<schedule-id>`，`§3.3 端点注` 注 2 同步；#15-#18 的 taskId 字段与 {id} 取值口径随注 2，端点构成与响应结构不变。
- 2026-09-30：Q6——#15/#18 zone 语义 = 解析后实际时区（缺省 = 进程系统时区），`§3.3 端点注` 注 6、`附录 B：裁决记录`。
- 2026-10-15：`§3 端点契约` 标题后新增范围说明引文块（问题 1 修复联动项：扩展阶段端点的范围声明与过渡期仲裁归属；其措辞于 2026-10-16 按仓库根 AGENTS.md 的 api.md § 前缀规则调整为 § 形态，现文见 `§3 端点契约` 标题后引文块）。
- 2026-10-16：`§3 端点契约` 标题改名——"3. 端点契约（基础 10 + 收尾 8）"→"3. 端点契约"（用户裁决；全库引用统一为`§3 端点契约`，各文档修订记录历史条目不回改）。
- 2026-10-17：errorCode `AGENT_NOT_FOUND` → `AGENT_NOT_EXIST` 重命名（5 处）、`§3.1 基础 10 个（第三周交付）` 的 #2 补该值、`§4 失败路径契约（errorCode 权威归属表）` 的「`AGENT_NOT_EXIST`」行端点集由「#1 #5 #7」扩为「#1 #2 #5 #7」、`附录 B：裁决记录` 补两行裁决记录（errorCode 重命名与 Agent 删除语义）。封闭集仍 11 值。T1-T3 不引用该值故不改；T4 是否补见 `附录 A：契约测试（T1-T3，随实现交付）`（可选）。同日：TechnicalSolution.md - `4.3 关键设计点` 的 (5) 终止语义标题经用户裁决二改对（「四类结束的统一收尾，另设第五类触发」→「五类结束的统一收尾，另设第六类触发」，`docs/design/AGENTS.md` 标题豁免例外首次适用）。
- 2026-10-18：记忆档随删改判——`附录 B：裁决记录` 新增“记忆档随删”行并作废 2026-10-17“记忆档保留”表述；正文 TechnicalSolution.md - `5.1 模块组成` (2) / (7)、TechnicalSolution.md - `8.7 命令行工具`、TechnicalSolution.md - ``11.3 扩展阶段：`/api/v1/agents` + 一句话生成 + 实时监听 + 文件浏览器``、DemandAnalysis.md - `5.2 定义一个 Agent：AGENT.md`、DemandAnalysis.md - `5.11 命令行工具`、DemandAnalysis.md - `12.2 未决事项`、DemandAnalysis.md - `13.1 功能验收` 与仓库根 `AGENTS.md` 同步改写；`POST /api/v1/agents` 孤儿拒绝复用 `INVALID_ARGUMENT`，封闭集仍 11 值。
- 2026-10-20：PT03 评审——端点路径前缀全库统一（12 处裸写补 `/api/v1`，含 `GET /info`、`GET /schedules`；`/api/v1/schedules` 前缀声明式简写保留）；契约表零改动，封闭集仍 11 值。
- 2026-10-21：PT03 评审——通知渠道 `type` 由单值 `webhook` 扩为四值枚举（`lark` / `wecom` / `dingtalk` / `webhook`），`§3.2 收尾 8 个（第四周交付）` 端点 #12 与 `§4 失败路径契约（errorCode 权威归属表）` 的 `INVALID_ARGUMENT` 触发条件同步（「渠道 type 非 webhook」改为「渠道 type 不在四值枚举内」）；`notify_channels` 表结构不变（`type` 本是字符串列），错误码封闭集仍 11 值。
- 2026-11-02：设计评审 P21 决议 2026-11-02 与设计评审 P22 决议 2026-11-02 同步落地——Sandbox 校验面收窄为动作形状与域名白名单；`§3.2 收尾 8 个（第四周交付）` 的 #12/#13 请求体说明与 `§4 失败路径契约（errorCode 权威归属表）` 触发条件同步；errorCode 封闭集仍 11 值。
- 2026-11-25：定时任务契约收口——`§3.2 收尾 8 个（第四周交付）` 的「`15`」行新增查询参数 includeRemovedTask（缺省 true）与每行运行时字段 taskRemoved（12 表列 + 1 运行时字段共 13 字段），「`16`」行每条记录新增 taskRemoved、明写永不 404 并移出 SCHEDULE_NOT_FOUND，「`17`」行成功 data 扩为 {started, sessionId}（忙时 sessionId 为 null、键不省略），「`18`」行保持同形 13 字段（原文不变）；`§3.3 端点注` 新增注 10；`§4 失败路径契约（errorCode 权威归属表）` 的「`SCHEDULE_NOT_FOUND`」行端点集收窄为 #17 #18 且触发条件改写为三项合取「无定义」判据（封闭集仍 11 值）；`附录 A：契约测试（T1-T3，随实现交付）` 的「`T3`」行追加 sessionId 两条断言；`附录 B：裁决记录` 补录三条裁决。
- 2026-12-04：契约补全——`§3.1 基础 10 个（第三周交付）` 的「`6`」行与「`10`」行补取值口径（#6 的 `provider` / `model` 取值、只含已注册的 Profile、可空字段为 null；#10 的 `version` 取自构建元数据缺失为 null；两端点数组顺序均不约定；字段集不变）；`§2 通用规则` 的「`用户身份`」行、`§3 端点契约` 的 errorCode 列总注、`§3.1 基础 10 个（第三周交付）` 的「`2`」行、`§3.2 收尾 8 个（第四周交付）` 的「`17`」行与 `§4 失败路径契约（errorCode 权威归属表）` 的「`INVALID_ARGUMENT`」行明确 `X-User-Id` 仅适用 #1/#5/#7、#2 与 #17 忽略该请求头（非法头值亦不报 400）；`§3.3 端点注` 注 10 与 `§4 失败路径契约（errorCode 权威归属表）` 的「`AGENT_NOT_EXIST`」「`SCHEDULE_NOT_FOUND`」行同步 Agent 目录不跟随软连接判据与目录探测失败（`INDETERMINATE`）收口 `INTERNAL_ERROR` 规则，「统一形状」段补 #2/#5 入口期目录探测失败 `500 INTERNAL_ERROR` 的 `sessionId` 与 `lastTermination` 取值；errorCode 封闭集仍 11 值；`附录 B：裁决记录` 补录三条裁决。
