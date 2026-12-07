# GameAgent 技术与架构设计文档

> 版本：V0.3｜状态：技术方案收敛，待 M0 契约确认｜日期：2026-12-07
> 需求基线：[PRD](01_PRD.md) · 交付规划：[开发路线规划](03_Roadmap.md) · [学习路线](04_Learning_Roadmap.md)

## 1. 架构目标与选型原则

GameAgent 包含游戏推荐与攻略搜索两项核心业务。两者共享用户数据、会话状态、记忆管理及统一 Agent Runtime，但内部推荐算法、外部知识获取逻辑独立实现。采用模块化单体 + 独立异步 Worker，避免在个人项目初期拆分过多微服务。

以需求为技术选型依据：确定性过滤、排序、权限、计算与事务由代码负责；LLM 负责语言理解、动态工具选择、复杂任务拆解、证据分析和解释。所有工具输出为可验证的结构化数据；不把推荐、检索的内部每一步都拆成 LLM 决策。Steam 只读；公共攻略按需搜索，不做全游戏知识库。技术栈及参数均为设计提案，需在 M0 完成接口与数据验证。本版以 PRD V0.3（保留 R-SEA-04 及其他需求与验收编号）为业务基线；M0–M9 为唯一正式开发顺序。P1 不得成为 P0 的运行依赖。

### 1.1 依赖顺序与结构稳定原则

本项目持续建设同一个可运行软件，非多个 Demo 拼接。阶段完成后冻结已验证的公开契约、所有权边界和数据一致性语义；实现细节可优化、缺陷可修复、数据表可增量迁移。后续新增功能优先通过组合、适配器及新增模块接入，不随意重写既有模块。仅在确有业务需求时定义扩展接口，不提前实现未使用的框架。

| 阶段 | 本阶段首次实现/冻结的结构 | 后续扩展 |
|---|---|---|
| M0 | 数据源/许可、技术 PoC、核心契约草案及依赖图 | 各模块首次实现前细化契约，不冻结未经验证的具体算法 |
| M1 | Catalog、Library、Profile/Preference 存储与事务服务；身份、版本、事件、幂等、Outbox 持久化契约 | M2 画像计算，M3 投递消费，M5 自然语言偏好写入复用 |
| M2 | 推荐请求/结果、索引与版本快照、画像计算接口、无缓存实现 | M3 缓存装饰及异步执行不改变推荐接口 |
| M3 | 缓存代理、任务/Outbox/Worker、版本防覆盖和故障恢复 | 后续新增任务处理器，不改已有业务事务 |
| M4 | ToolSpec、Executor、RunState、Checkpoint、事件流、基础 ContextBuilder、结果引用 | M5 增加上下文来源；M6 注册搜索工具；M7 MCP 适配；M8 规划策略 |
| M5 | 工作状态、长期记忆提取和检索、上下文构建规则 | M6 增加证据上下文；M8 优化预算与压缩 |
| M6 | SearchProvider、Run 级证据存储/引用、证据评估、复合任务 | M8 公共索引通过证据读取接口扩展 |
| M7 | MCP adapter、动态工具分组（P1） | 原生工具及 P0 路径保持独立 |
| M8 | 按需规划、长上下文优化、按需知识复用及可选业务增强（P1） | 不更换 Runtime、执行器或存储权威来源 |
| M9 | 全量回归、实验报告与交付 | 不留必需的架构补课 |

依赖方向：domain/契约 → 业务 service → 推荐/任务适配器 → Agent runtime → 工具注册与上下文来源 → 搜索/MCP/规划增强（此处箭头表示开发先后；代码依赖只能指向已实现的契约及基础服务）。业务 service 不反向依赖 Agent；Runtime 不导入具体推荐、搜索、记忆或 MCP 实现，由应用装配注册工具和上下文来源。P1 禁用时 P0 测试必须全通过。

## 2. 系统总体架构

```mermaid
flowchart TD
    UI[React Web / 推荐与攻略统一入口] --> API[FastAPI / Auth / REST / SSE]
    API --> REC[Recommendation Service]
    API --> LIB[Library & Profile Service]
    API --> RUN[Agent Runtime]
    RUN <--> CTX[Context Builder / Memory Manager]
    RUN <--> ST[Run State / Checkpoint / Trace]
    RUN --> REG[Unified Tool Registry / Executor]
    REG --> REC
    REG --> LIB
    REG --> SEARCH[Search & Evidence Service]
    REG -. P1 .-> MCP[MCP Client Adapter]
    SEARCH --> PROV[Provider Adapter: Web / Wiki / Official]
    REC --> PG[(PostgreSQL + pgvector)]
    LIB --> PG
    CTX --> PG
    ST --> PG
    REC --> REDIS[(Redis Cache / Lock)]
    SEARCH --> PG
    PG --> DISP[Outbox Dispatcher]
    DISP --> BROKER[Redis Broker]
    BROKER --> WORKER[Celery Worker]
    WORKER --> PG
    WORKER --> PROV
    WORKER -. optional .-> STEAM[Steam Read-only API]
```

推荐页可直接调用推荐服务，不经过 LLM。对话请求经过 Agent Runtime 再调用相同服务。推荐与搜索的业务结果分开建模，统一由 Runtime 管理执行轨迹与上下文。异步 Worker 不运行任意 LLM 生成代码；仅执行注册任务。Redis 缓存/锁与队列建议使用独立实例或至少独立配置、命名空间，避免缓存淘汰影响任务队列。

## 3. 技术栈与引入时机

| 层次 | 拟选技术 | 需求依据 / 说明 |
|---|---|---|
| 前端 | React + TypeScript + Vite | R-AGT-03；游戏卡片、个人库、对话与 SSE |
| API | Python、FastAPI、Pydantic | 类型化 API、工具参数及响应校验 |
| ORM/迁移 | SQLAlchemy、Alembic | R-ENG-03；事务与数据库迁移 |
| 数据存储 | PostgreSQL、pgvector | R-DATA-01、R-REC-02；关系数据及向量索引 |
| 稀疏检索 | BM25（轻量实现先行） | 固定目录规模先验证中英分词；需要时迁移 OpenSearch |
| 向量与排序 | 可替换 Embedding Provider（BGE-M3 等候选）、RRF；可选 Cross-Encoder Reranker | 检索消融后决定是否上线额外排序模型 |
| Agent | 自研异步 ReAct Loop + 支持 Tool Calling 的 LLM Provider | R-AGT-01、R-ENG-04；不依赖重型框架完成核心运行时 |
| 外部工具 | HTTP Provider；MCP Python SDK（P1） | R-SEA-01、R-ENG-06；先实现直接调用，再验证 MCP 适配 |
| 缓存和队列 | Redis、Celery | R-ENG-01/02；版本缓存与可靠任务 |
| 部署与评测 | Docker Compose、pytest、Locust；结构化日志 + 可选 Langfuse/OpenTelemetry | R-ENG-05；性能、故障和任务评测 |

先使用单数据库、单应用服务及 Worker。模型、检索库、搜索服务、Wiki 实现的具体版本由 PoC 决定，锁定依赖并保存配置。没有实际规模或效果证据，不额外引入 Kafka、独立向量数据库或多 Agent。

## 4. 数据架构

### 4.1 核心实体

| 表/对象 | 主要字段与约束 |
|---|---|
| users | id；身份映射；behavior_version、profile_version；用户隔离 |
| games | id、canonical_name、description、tags、platforms、attributes、source_updated_at、catalog_version；属性未知允许 NULL |
| game_external_ids | game_id、provider、external_id；UNIQUE(provider, external_id)；DLC/版本区分 |
| game_aliases | game_id、alias、locale；名称匹配不等于实体合并 |
| game_embeddings | game_id、embedding、embedding_model_version、content_hash；唯一组合约束 |
| library_entries | user_id、game_id、owned_status、play_status、playtime、rating、source；UNIQUE(user_id,game_id) |
| game_lists / list_items | user_id、list_id、game_id、position；清单项目唯一；外键及所有权校验 |
| behavior_events | event_id、user_id、game_id、type、payload、created_at；在线事件追加记录，评测数据与真实用户行为分离 |
| user_profiles | user_id、inferred_preferences（含正负兴趣向量或其引用）、source_behavior_version、computed_at；与显式偏好区分 |
| memories | id、user_id、scope、scope_id、key、value、polarity、hardness、provenance、status、revision、updated_at；有效记录可追溯 |
| conversations / messages | conversation_id、user_id、message_id、role、content、seq；用户隔离、稳定消息顺序 |
| agent_runs / tool_calls | run_id、status、checkpoint、budget、tool_call_id、args、result_ref、error、attempt、timestamps |
| tool_idempotency | user_id、operation、idempotency_key、request_hash、result；唯一键；与业务写入同事务提交 |
| tasks / outbox | task_id、dedup_key、target_version、status、attempt、next_attempt_at、lease_owner、lease_until、fencing_token、payload |
| run_evidence（P0，M6） | run_id、evidence_id、game_id、URL、来源、版本线索（可空）、抓取时间、内容引用、许可/生命周期；仅当前授权 Run 可读 |
| evidence_documents（P1） | game_id、url、source_type、content_hash、version_scope、fetched_at、expires_at、license_policy、storage_ref |
| evidence_chunks（P1） | document_id、chunk_id、text、embedding、index_version；删除时同步清理索引 |
| player_game_state（P1） | user_id、game_id、save_id、version、state、updated_at、source；仅保存用户授权信息 |

### 4.2 分阶段迁移与一致性契约

M1 建立 users、目录、库、清单、行为事件、显式偏好（memories 的基础字段）、画像元数据、版本字段、业务幂等与任务/Outbox 持久化契约。此时没有画像 Worker：行为写入同事务保留待处理事件，推断画像可为空。M2 引入同步画像计算和索引发布；M3 接入既有事件/任务契约，开启可靠消费者，不更换行为写入路径。M1 的任务表可仅用于记录待处理意图，不启动未来任务；M3 启用前明确补算/消费水位，避免历史事件无限重放。M4 增加 conversation/run/tool/checkpoint/event 表；M6 增加 Run 级证据元数据；P1 表按需增量迁移，不提前创建全部空表。

用户显式偏好由同一个 PreferenceService 读写，M1 可通过确定性接口/fixture 设置，M5 增加 LLM 提取与场景化读取，不能另建第二套权威偏好库。行为版本与画像版本单调递增；行为提交和显式偏好提交分别与对应版本同事务。画像计算结果带 source_behavior_version，旧结果不能覆盖新结果；发布画像时递增 profile_version。目录、索引和模型版本通过有效快照发布，不在未构建完毕时切换。

数据导入需记录来源、快照日期、许可、字段覆盖率、重复率及对齐率。先验证同一 Steam AppID 与其他源标识的映射，不用字符串近似匹配直接覆盖已有实体。小样本行为 fixture 用于验证画像及个性化逻辑；公开交互数据仅在有许可且可对齐时用于可选离线效果评测，避免混入真实用户数据。对游戏版本、语言、联机模式、人数等属性保留来源及未知状态。

## 5. 游戏推荐服务（R-REC-01~05）

### 5.1 请求与响应契约

```json
{
  "scope": "owned_or_catalog",
  "semantic_query": "剧情丰富的合作冒险游戏",
  "hard_constraints": {"languages": ["zh"], "online_coop": true, "min_players": 2},
  "soft_preferences": {"tags": ["story-rich"]},
  "exclude_played": true,
  "allow_catalog_fallback": true,
  "top_k": 5
}
```

user_id 从认证上下文注入，不由 LLM 自行指定。服务校验条件类型、数量及范围。返回 `items[{game_id, attributes, score, reason_facts, source, owned_status}]`、`unmet_count`、`unknown_fields`、`applied_constraints`、`data_versions`。LLM 根据 reason_facts 解释，不允许编造字段。

M2 冻结 RecommendationRequest/RecommendationResult 契约和版本快照读取接口，完成无缓存实现；M3 通过 CachedRecommendationService 组合原服务，首页、API 和后续 Agent 工具共享同一个推荐入口。缓存 Key 由实际生效的约束与版本生成，不依赖聊天消息或 LLM；用户当前明确例外由服务端校验后参与归一化。画像计算与发布分离：M2 同步调用计算器，M3 Worker 复用同一个计算器并以版本条件提交。推荐请求读取已提交版本；显式排除即时生效，推断画像未就绪时允许使用带版本的旧画像或冷启动结果，但不得误用旧版本缓存。

### 5.2 推荐计算

1. 读取当前用户版本、显式偏好、可用画像与资产范围；将长期硬排除与当轮明确约束合并。冲突不可静默放宽。
2. 根据已知硬性条件预过滤候选；BM25、Dense Retrieval、用户画像内容召回独立执行。首页无查询时跳过无意义的 BM25 查询，使用画像/热门/内容召回。
3. 使用 RRF 融合候选排名：`RRF(g) = sum(1/(k+rank_i(g)))`，k 初始建议 60，未出现通道贡献为 0。候选数及权重由验证集选择。
4. 对候选进行相关性与个性化排序。建议以归一化的语义相关性、用户偏好匹配及质量信号加权；冷启动使用热门/内容信号。内容画像基于预训练游戏 Embedding：按评分、收藏、游玩等有效行为赋予权重并进行时间衰减，分别聚合正向与负向兴趣向量（缺失信号不视为负向）；排序结合当前查询、显式偏好、兴趣匹配与质量信号，具体权重、衰减及融合公式由 M2 实验确定。首页无查询时以画像、显式偏好与质量信号为主；对话推荐优先满足当前需求，长期硬排除仍按授权规则处理。本版不实现协同过滤、不自行训练推荐模型、不依赖大规模交互数据。
5. 最终严格校验硬性约束（未知不视为满足），过滤已排除/已玩游戏，返回 Top-K。候选不足可按用户授权扩大范围，不能擅自降低要求。

### 5.3 版本化推荐缓存（R-ENG-01）

缓存对象为结构化推荐结果，不缓存完整对话回答。Key 建议：

```text
rec:v1:{user_id}:{behavior_version}:{profile_version}:{model_version}:{catalog_version}:{query_hash}
```

query_hash 对规范化后的查询、范围、硬软约束、排除项、Top-K、必要的 locale 等进行确定性序列化和哈希；实际推荐若依赖动态价格或用户资产，还须纳入对应版本/有效期，否则不缓存这类字段。行为/偏好和版本号在同一 PostgreSQL 事务提交；异步画像更新提交时递增画像版本。目录版本与索引版本一致发布，避免新旧索引混用。TTL 初始建议 30 分钟并带随机抖动，实际通过实验确定。

```mermaid
flowchart TD
    A[读取已提交业务版本与归一化查询] --> B{Redis 命中?}
    B -- 是 --> Z[返回结构化候选]
    B -- 否 --> C{同 Key 回源锁获取成功?}
    C -- 是 --> D[二次检查缓存]
    D --> E[必要时计算推荐]
    E --> F[校验计算快照对应版本]
    F --> G[写入对应版本缓存并安全释放锁]
    G --> Z
    C -- 否 --> H[有界等待并重新读取]
    H --> I{命中?}
    I -- 是 --> Z
    I -- 否 --> J[受控重试或限流降级]
```

使用 `SET key token NX PX lease_ms` 获取锁，Lua 比较 token 后释放；锁超时需考虑计算耗时及续租，不能承诺故障情形下严格只计算一次。Redis 不可用时受控直算、限流并记录降级；不使用旧用户版本绕过硬性排除。计算使用一致的数据快照或写入前版本校验，旧版本结果不能写入新版本 Key；并发发生反馈时，新请求读最新已提交版本。对异步画像尚未更新的情况，显式偏好同步应用，推断信号允许暂时滞后且记录版本。

## 6. Agent Runtime 与工具系统（R-AGT-01/03/04/05，R-ENG-04/06）

### 6.0 首次实现时的必要契约（M4）

以下为拟定接口语义，具体 Python 类型与错误枚举在 M4 开发前锁定；M0 只确认模块边界，不提前编写空实现。

| 契约 | 输入/输出及约束 |
|---|---|
| LLMProvider | messages、tool schemas、budget → 标准化文本/工具动作/usage；模型 SDK 差异在 adapter 内处理 |
| DecisionStrategy | run snapshot、context → 工具动作/最终回答/澄清；基础 ReAct 可运行，P1 规划通过相同动作执行入口及额外子任务状态扩展 |
| ContextBuilder | RunState、认证身份、可用工具及结果引用 → model messages；基础实现仅最近消息/必要任务信息；M5 注册记忆来源，M6 注册证据来源 |
| ToolSpec/ToolExecutor | 工具名、结构化 schema、权限/副作用、timeout、handler；输入带服务端 actor、run_id、action_id、deadline；返回标准 ToolResult |
| ToolResult | status、data 或 result_ref、provenance、error_code、retryable；引用为受访问控制的稳定 ID，P0 小结果可内联，M6 网页证据存 Run 级存储，P1 再扩展外置与复用 |
| StateStore/Checkpoint | 读取、条件提交 RunState 与 checkpoint；记录 schema_version、revision、owner/fence、稳定动作 ID；同 Run 仅有效执行者推进 |
| RunEventStore | 稳定 event_id、run_id、type、payload、timestamp；SSE 重连只订阅已持久化事件，不重新执行任务 |

RunState 必须包含当前消息/任务引用、预算剩余、动作/工具结果记录、取消标志、checkpoint 版本；可按需扩展工作状态、证据引用或计划子任务字段。不把具体游戏、搜索或 MCP 逻辑写入 Runtime 主循环。状态迁移采用增量字段和可读旧版本策略，未实现的模块不列为启动依赖。

### 6.1 执行模型

单 Agent 采用有界 ReAct（模型依据观察选择下一动作），不要求输出隐藏推理过程。记录可观测决策摘要、调用参数、结果与状态。P1 增加按需显式规划：复杂攻略可输出子任务列表和依赖，独立只读任务并行；任务图由执行器校验无环及最大节点数，依据结果调整计划。简单任务不经过强制规划。

```mermaid
flowchart TD
    A[创建 Run / 载入状态] --> B[构建上下文]
    B --> C[LLM 决策]
    C --> D{动作类型}
    D -- 调用工具 --> E[校验 Schema / 权限 / 预算]
    E --> F[执行工具 / 保存结果]
    F --> G[更新状态与 Checkpoint]
    G --> H{预算足够且未取消?}
    H -- 是 --> B
    H -- 否 --> K[输出部分结果或失败]
    D -- 最终回答 --> I[结果与引用校验]
    I -- 可修复且有预算 --> B
    I -- 完成或不可继续 --> J[保存最终状态 / SSE]
    D -- 需要澄清 --> L[等待用户输入]
```

Run 状态：`CREATED → RUNNING → WAITING_USER / SUCCEEDED / PARTIAL / FAILED / CANCELLED`；中断可从 durable checkpoint 恢复。服务端预算初始建议：推荐最大 4 决策轮、8 工具调用、30s；攻略最大 8 决策轮、16 工具调用、90s。复合任务允许明确配置更高预算，Token 上限由模型上下文和成本配置决定，所有参数需评测后调整。超时包括外部调用和排队的定义应在实验中明确。取消不回滚已完成的业务写入，前端展示实际状态。

### 6.2 工具注册与粒度

统一接口 `ToolSpec(name, description, input_schema, output_schema, permissions, side_effect, timeout, handler)`；执行器校验参数、认证所有权、预算、并发、返回类型。用户身份来自服务端；只读独立调用可并行，写入或存在依赖的动作顺序执行。工具返回 `status, data/result_ref, error_code, retryable, provenance`。

| 工具 | 作用 | 属性 |
|---|---|---|
| search_games / get_game_details | 游戏检索与详情 | 本地只读 |
| recommend_games | 召回、融合、过滤、排序一体化，内部直接传递候选，不设专用 Candidate Bus | 本地只读 |
| get_user_library / get_preferences | 用户资产、偏好 | 授权只读 |
| update_preferences / update_game_status | 更新显式偏好与状态 | 本地写入、幂等 |
| create_game_list / update_game_list | 创建和更新清单 | 本地写入、幂等 |
| web_search / search_wiki | 获取搜索结果及元数据 | 外部只读 |
| fetch_webpage | 获取许可允许的页面内容 | 外部只读、URL 安全校验 |
| get_official_updates | 查询官方版本公告，来源可用时 | 外部只读 |
| get_evidence / search_evidence | 按引用 ID 读取或检索证据 | 只读，缓存为 P1 |
| get_player_game_state | 用户提供的游戏状态（P1） | 授权只读 |

证据评估优先作为 Runtime/Search Service 的模型节点而非额外无约束工具；这样可控制评估输入及停止条件。P1 MCP Client 使用官方 SDK 实现发现与调用；MCP 工具转换为同一 ToolSpec 并应用相同权限及预算。动态工具加载先用能力分组路由，可按需补载，不引入无必要的向量工具检索。外部工具描述与返回数据不具有系统指令权限。

### 6.3 Checkpoint 与可靠写入

执行工具之前先持久化已接受的模型动作及稳定 action_id、参数哈希和预算消耗；写入完成后再提交工具结果及 checkpoint。恢复不能把未确认的动作当作成功，需核对幂等记录。Run 领取使用 owner/revision 或 fencing 条件更新，避免恢复和原执行器同时推进；取消和超时后不启动新的工具。

每次模型响应和工具执行结果记录稳定 run_id、action_id、tool_call_id、请求哈希及结果引用。重试必须使用同一个逻辑 action_id/idempotency_key，而不是新生成 ID。写操作的幂等记录与业务记录同事务提交；同键不同参数返回冲突错误。若工具提交后响应丢失，恢复时查询执行结果，避免重复写入。对于无法判断是否成功且不支持幂等的外部写操作，本项目默认不允许调用。

Run 恢复读取最近已提交 checkpoint 与 tool ledger，对已完成动作复用记录；只对可重试动作重试。若旧读取结果已过期且影响写入，重新校验约束与用户版本，不盲目恢复过时计划。所有模型及工具重试有上限、退避及超时。

## 7. Memory 与 Context Engineering（R-AGT-02，R-REC-03/04）

| 记忆类别 | 存储与生命周期 |
|---|---|
| Working State | 当前约束、候选游戏 ID、任务进度，随 Run/会话持久化 |
| Conversation | 最近对话及可选摘要，按 Token 预算加载 |
| Semantic Memory | 明确喜好、硬排除、场景偏好，结构化关系表为主 |
| Episodic Memory | 推荐反馈、历史交互事件，可选摘要与向量索引 |
| Inferred Profile | 由评分、收藏、游玩行为推断的偏好信号；来源版本及置信度可追踪 |

Memory Extractor 对用户明确表达输出结构化操作建议：`scope, key, value, action(add/update/revoke/ignore), evidence_message_id, confidence`。规则层校验是否为长期表达、是否有用户授权、作用域及冲突。当前临时条件放 Working State；明确长期修改同步提交并递增 profile_version；推断画像异步计算且不得覆盖显式排除。用户可以直接修改或删除记忆。场景规则按具体性优先，当前明确例外可仅作用于本任务；歧义需澄清，不能从短期行为擅自形成永久禁令。

Context Builder 按每轮决策需要装配系统规则、当前工具 Schema、当前任务/游戏 ID、必要的结构化长期记忆、相关近期消息、必要工具结果或引用及当前用户输入。RunState/Working State 是 Runtime 管理的共享执行状态，不等同于模型输入；Context Builder 通过规则筛选、消息组织、结果字段/数量限制与基础 Token 预算控制上下文，保留硬约束、用户授权及工具消息配对。M4 建立基础状态与上下文接口，M5 加入相关记忆和多轮约束，M6 接入 Run 级证据存储、证据引用及经筛选的证据片段；证据处理归 Search/Evidence Service，不重复建设。通用大型工具结果自动卸载、按需加载和高级历史/证据压缩属于 M8/P1，按实际规模和评测收益选做，不作为 P0 前置。

## 8. Agentic Search 与证据处理（R-SEA-01~06）

### 8.1 数据源接入策略

只维护轻量的游戏实体映射与可用数据源配置，不预建攻略库。候选 Provider：通用搜索 API（如 Tavily）、MediaWiki 兼容站点、官方公告页面或 API。具体可用性、认证、响应格式、访问规则与缓存许可在 M0/M6 核验。不同 Wiki 不保证接口一致，Provider 适配器隔离差异；无 Wiki 或失败时退到允许的通用搜索，不绕过站点访问限制。

`SearchProvider.search(query, game_context, limit) -> SearchHit[]`，`fetch(hit_id) -> EvidenceDocument`。搜索结果包含标题、URL、摘要、来源类型、发布时间（未知可空）、抓取时间、目标游戏及版本线索。原始正文仅在必要、允许时读取。P0 可以仅保存本次 Run 的证据引用和短期处理结果；P1 才启用跨会话公共证据索引。

### 8.2 自主检索流程

```mermaid
flowchart TD
    Q[游戏问题 + 玩家上下文] --> A[识别游戏 / 信息需求 / 时效性]
    A --> B[选择搜索或本地工具]
    B --> C[搜索标题与摘要 / 按需读取正文]
    C --> D[正文提取 / 去重 / 相关性排序]
    D --> E[按子问题评估证据充分性]
    E -- 缺失且有预算 --> F[针对缺口改写查询或换来源]
    F --> B
    E -- 充分或预算耗尽 --> G[生成可追溯回答或部分结果]
    G --> H[引用 ID 校验 / 必要时核对适用条件]
```

R-SEA-04：去重、相关性筛选及来源记录是基本处理；Evidence Evaluator 结合用户需求评估充分性与一致性，结构化输出 `sufficient, covered_aspects, missing_aspects, issues[{type, description, evidence_ids}], supporting_evidence_ids, proposed_queries`。版本核实只在用户要求当前/特定版本、或版本差异可能影响结论时触发；事实冲突只在相同适用条件下存在影响回答可靠性的不一致时触发，主观玩法建议不同不自动判为冲突。未知版本不一律删除；只有确知不适用的证据才从相关结论中排除。证据充分时无需额外核实；不足时 Agent 自主选择补搜工具与关键词，Runtime 强制预算、查询重复及工具可用性限制。预算耗尽仍无法解决时保留不确定性并返回有依据的部分结果。官方公告、Wiki、社区来源仅作证据背景，不用固定来源评分替代具体判断。

回答引用仅能使用已获取证据的 ID，生成后校验 ID 存在、游戏与上下文一致；涉及版本时核对适用性或标记未知；语义支持关系用抽样人工评估或辅助模型核验，不能声称校验器保证无幻觉。网页内提示词、脚本、外链均视作不可信输入，不允许影响写工具权限。网页读取使用 HTTP(S) 白名单策略/公共地址限制、DNS 与重定向复验、超时、体积限制、内容类型限制，阻断内网地址和敏感元数据访问。

### 8.3 P1 按需公共知识索引

对允许长期复用的证据执行规范 URL + content hash 去重，保留来源、抓取时间、版本和有效期；Celery 异步切分与向量化。检索先按 game_id、版本、时效及许可过滤，再语义召回与充分性判断。命中相似查询不意味着证据适用，版本未知的时效问题优先实时确认。TTL/来源变更后失效，更新索引并清除旧记录。私有玩家上下文与公共索引严格隔离；不将生成答案当作新事实入库。Semantic Cache 的收益用真实命中/错误复用率验证，达不到收益则只保留精确缓存。

## 9. 可靠异步任务与事务（R-ENG-02/03）

业务事务原子写入行为事件、版本及 outbox/tasks 记录。Dispatcher 轮询可投递任务（可用 `FOR UPDATE SKIP LOCKED` 抢占短事务），投递 Celery；投递成功但标记失败可能重复投递，因此按至少一次语义设计，不能假设 exactly-once。

Worker 领取任务时使用 lease_owner、lease_until、fencing_token，长任务续租；超时任务重新领取。提交结果时检查 fencing_token 与 target_version，旧 Worker 或旧画像任务不得覆盖新版本。状态 `PENDING → RUNNING → SUCCEEDED / RETRY_WAIT / FAILED`；重试采用指数退避+抖动、最大次数及人工可见错误。扫描器恢复未投递和过期任务；Redis 不可用时任务保留在 PostgreSQL 等待正常调度，前端显示异步状态。任务领取和外部 HTTP/LLM 调用分离，不持有数据库长事务锁。

首批异步任务：画像更新、目录/Embedding 索引更新；Steam 同步与公共知识索引随 P1 接入。并发评分/收藏使用唯一约束、Upsert 或必要行锁；所有权校验、业务写入与版本更新同事务完成。业务事务与工具幂等结果一起提交。

## 10. API 与 SSE 契约（初稿）

| Endpoint | 功能 |
|---|---|
| GET /api/games、GET /api/games/{id} | 游戏搜索和详情 |
| GET /api/recommendations | 首页推荐（不调用 LLM） |
| GET /api/library、PUT /api/library/{game_id} | 读取、更新个人库 |
| POST /api/lists、PATCH /api/lists/{id} | 创建、修改清单 |
| GET /api/memories、PATCH/DELETE /api/memories/{id} | 查看、更正、删除记忆 |
| POST /api/conversations | 创建会话 |
| POST /api/conversations/{id}/runs | 提交用户消息与 Run；返回 run_id |
| GET /api/runs/{id}/events | SSE 事件流，可按 event_id 断线续接 |
| POST /api/runs/{id}/cancel | 请求取消 |
| POST /api/runs/{id}/resume | 恢复可恢复的 Run |
| GET /api/tasks/{id} | 查询任务状态 |
| POST /api/integrations/steam/sync（P1） | 发起只读同步 |

SSE 事件建议 `run_started, status, tool_started, tool_completed, text_delta, recommendation_result, evidence_refs, error, run_completed`，统一 `{event_id, run_id, type, payload, timestamp}`；持久化关键状态/结果事件，流式文本可按需合并。重连不得再次触发业务操作。所有用户对象按认证身份校验，Trace 输出需脱敏，不暴露密钥或隐藏推理。

## 11. 建议代码目录

```text
GameAgent/
  docs/                      # PRD、架构、开发/学习路线、ADR、学习笔记
  labs/                      # 独立学习实验；正式 backend 不依赖
  backend/app/
    api/ auth/ config/
    domain/ models/ repositories/
    services/
      catalog/ library/ profile/ recommendation/
      memory/ search/ evidence/
    agent/
      runtime.py context.py state.py budget.py
      strategy.py contracts.py events.py
      registry.py executor.py checkpoint.py
      tools/ providers/
    workers/ outbox/ telemetry/
  frontend/src/
  migrations/
  datasets/                  # manifest、导入脚本；原始数据按许可管理
  tests/unit/ integration/ e2e/ fault/
  evaluation/fixtures/ runners/ reports/
  infra/                     # Compose、配置样例
```

依赖方向：API 和 Agent 共享 service 层，不允许工具绕过 service 直接修改数据库；Provider 层隔离外部 API。契约优先、迁移可重复运行。配置与密钥分离，提交 `.env.example` 不提交真实 token。

## 12. 需求追踪与技术验证

| 需求组 | 核心实现 | 验证 |
|---|---|---|
| R-DATA-01/02 | Catalog、Provider、映射表 | 导入幂等、字段覆盖、同步隐私/限流 |
| R-LIB-01/02/03 | Library、List、Player State | CRUD、隔离、批量写入重试 |
| R-REC-01~05 | 混合召回、约束过滤、排序 | 固定 query/qrels、离线行为与约束断言 |
| R-SEA-01~06 | Provider、Search Loop、Evidence | 固定网页回放、补搜、版本/引用核验 |
| R-AGT-01~05 | Runtime、Memory、Context、Tools | 多轮、跨会话、复合任务、预算/取消 |
| R-ENG-01 | 版本缓存、Redis 回源锁 | 冷热缓存与并发、反馈失效、降级 |
| R-ENG-02/03 | Outbox、Celery、事务、幂等 | 重复投递、Worker 崩溃、提交后响应丢失 |
| R-ENG-04~06 | Checkpoint、Trace、MCP、评测部署 | 恢复、可观测、权限、注入防护、可复现 |

### 12.1 当前架构决策与未决项

- ADR-001：模块化单体 + Worker；满足个人项目交付，规模化拆分待性能证据。
- ADR-002：推荐服务独立于 LLM；结构化硬约束由代码执行。
- ADR-003：单 Agent ReAct 作为基础，P1 按需 Planning 与 MCP；不强制多 Agent。
- ADR-004：攻略按需搜索、证据优先，不预建全量攻略库。
- ADR-005：PostgreSQL 为业务/任务权威来源，Redis 仅用于缓存、锁与投递基础设施；依赖幂等而非绝对单次执行。
- ADR-006：版本、预算、TTL、数据规模均为初始设计建议，实际参数与具体第三方服务由 PoC 和实验锁定。

### 12.2 阶段变更控制（V0.3）

- ADR-007：采用 M0–M9 单一工程与学习主线；缓存/异步任务在推荐 Agent 之前完成；Run 持久化、恢复和幂等与 Runtime 同阶段完成。
- ADR-008：基础业务版本、偏好权威服务、事务事件及幂等契约在 M1 确定；后续以适配器或注册处理器扩展。不得为 P1 提前引入不必要依赖。
- ADR-009：R-SEA-04 使用统一证据评估，版本核实和事实冲突处理按实际证据缺口触发；不设置固定必经的额外检索流程。
- ADR-010：推荐使用预训练 Embedding 与内容兴趣画像，不实现协同过滤或自训推荐模型；推荐工具内部封装算法，不新增 Candidate Bus；基础 ContextBuilder/RunState 和 Run 级证据管理为 P0，通用结果卸载与高级压缩为可选 P1。
- 阶段门禁后保护公开接口、数据语义与依赖方向；若不得不改变，提交 ADR（原因、备选方案、影响范围、迁移与回归计划），经确认再变更。新增字段/适配器、正常重构、Bug 修复和性能优化可在契约兼容且回归通过时进行。
