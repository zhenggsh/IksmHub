# AOS（Agent Operation System）系统介绍

> 来源：zhenggsh/AOS `mydoc/AOS_intro.md`（master，commit `680bf45ffed8dbb506191077706ac0775c82c13a`，提交说明「feat: add RAG knowledge base retrieval」，2026-12-21 22:02 Asia/Shanghai；文档版本 V1.0，编制日期 2026-11-09）
> 适用读者：产品、架构、后端、前端、平台工程、安全与测试人员
> 上位文档：《AOS（Agent Operation System）企业级智能体平台设计——基于 Qwen Code CLI》V1.2、《AOS MVP 系统生成实施规范》V1.0
> 收录说明：按 IksmHub 知识条目收录，章节顺序与上游一致。三段 mermaid 源码按上游原文保留（分层架构图已按上游加入 RAG Worker）。配图沿用本目录 `files/`（与上游 `mydoc/files/` 同一套截图，树 `054d257b26103c72a2ab0c57e7c4f2ae38986773`，本次不重写），正文两处图片使用从本文件可解析的相对路径。§1.2 第 3 点句末「支持计费数据支持！！。」按原文收录，不扩写成计费系统。§1.4 写明现已包含租户 RAG 知识库（五类切分、向量索引、多库检索、Rerank、REST 工具与 Python Skill）；其余暂不交付的能力标为未实现。不补充上游未写的功能，也不把建设目标写成已交付能力。
> 配图：`files/定义中心-测试.png`、`files/运行中心-运行.png` 为正文引用。`files/定义中心-模型.png` 为同目录相关截图，正文未引用，不单列成一节。

本文用于整体介绍 AOS 系统：先说明建设背景与目标，再逐模块说明四个组成部分的职责与边界，最后给出系统架构、目录结构、技术栈、运行与维护和核心数据结构。

---

## 1. 设计背景

### 1.1 业务背景

企业引入大模型能力时，常见的问题不是「模型不可用」，而是缺少一套能把模型、工具、数据、权限和审计统一管起来的运行底座：

- **接入碎片化**：不同团队各自直连上游模型，密钥散落、无法统一限流与计费。
- **执行不可控**：智能体直接跑在开发机或宿主进程里，文件系统、网络、Shell 权限没有边界，高风险操作缺少人工确认环节。
- **过程不可见**：一轮对话的模型调用、工具调用、失败与用量没有结构化记录，出问题难以回溯。
- **交付不可迁移**：智能体定义与运行环境耦合，换环境就无法复现，无法脱离 Web 独立运行。

### 1.2 设计立场

AOS（Agent Operation System）以 **Qwen Code CLI 0.26.4** 作为企业智能体执行底座，构建一套**企业多租户的智能体运营平台**。核心设计立场：
1. **设计与运行分离**：设计模块专注于智能体能力开发的集成，可进行有限的测试；运行模块负责智能体执行的管控、沙箱、审批、记忆和迭代等；
2. **独立的后台运行**：后台智能体不依赖于Web运行，可实现快速的移植、后台能力定制与封装、实现企业级的智能体运行管理。
3. **独立的监控运营**：使用同一的后台监控智能体运行状态、资源用量、异常事件等，提供统一的界面与接口，支持计费数据支持！！。
4. **运行工作台双入口**：同一套 Agent 工作台能力，支持「控制台内访问」与「独立无壳访问」两种方式，便于运营人员在完整三中心里操作，也便于业务系统用绝对 URL 嵌入或单独打开。

**方式一 · 控制台内访问（带壳）**：经运行中心顶栏／侧栏进入，保留三中心导航与系统风格切换。

```text
http://127.0.0.1:3000/run/agents/<agentId>
# 样例
http://127.0.0.1:3000/run/agents/b027ed98-1a8c-4f12-bd16-aa659ea00c21
```

**方式二 · 独立无壳访问（嵌入／单独打开）**：不渲染顶栏与中心侧栏，全视口仅工作台；复用同源会话 Cookie，未登录先登录再回跳原 URL；无跨中心主导航。可选 `conversationId` 深链到指定任务。本地开发请用 `http://127.0.0.1:3000`（Vite 绑定 IPv4）。

```text
http://127.0.0.1:3000/run/embed/agents/<agentId>
http://127.0.0.1:3000/run/embed/agents/<agentId>?conversationId=<conversationId>
# 样例
http://127.0.0.1:3000/run/embed/agents/b027ed98-1a8c-4f12-bd16-aa659ea00c21
http://127.0.0.1:3000/run/embed/agents/b027ed98-1a8c-4f12-bd16-aa659ea00c21?conversationId=84306687-6aa9-4855-81b0-f28ed01041c5
```

两种方式共用同一工作台与 `/api/v1` 控制面；独立页本阶段不做跨站匿名令牌，需同站或先完成登录。

### 1.3 建设目标

| 目标 | 说明 |
| --- | --- |
| 统一模型接入 | 租户管理员在 Web 配置多个 OpenAI 兼容模型端点、模型与凭证，并对智能体授权使用 |
| 工作区隔离 | 每个智能体独立、持久、可版本化的运行目录，租户之间不可互访 |
| 多模式编排 | 实现多种模式的智能体编排，包括顺序、并行、条件、循环、ReAct、Plan-Execute 等模式 |
| 工具集成 | 集成各种形式的外部能力，包括公开的API，MCP接口，业务自定义接口等|
| 能力开放 | 智能能力通过接口对外提供，实现开放的对外赋能 |
| 独立运行包 | 每个 Agent 输出为完整目录＋文件，不依赖 Web 进程即可交互执行 |

### 1.4 首版边界

AOS MVP 聚焦基础闭环的完整实现，现已包含租户 RAG 知识库（五类切分、向量索引、多库检索、Rerank、REST 工具与 Python Skill）。其余暂不交付多 Agent 自动编排、Plan-Execute、Reflexive Agent、企业长期记忆、Workflow、跨 Runner 高可用、Responses API 以及 Anthropic／Gemini 原生协议。数据模型保留 `pattern`、`protocol` 等扩展字段，但 API 拒绝非 MVP 值，不显示为已可用功能。

---

## 2. 主要模块

AOS 由四个模块组成：**定义中心、运行中心、运维中心**为可独立构建、独立启动的 Web 系统；**独立 Agent 运行后台**为无 Web 依赖的目录＋文件型运行包。

```mermaid
flowchart LR
    D[定义中心<br/>Definition] -- 发布 Agent Package --> P[(受控运行包<br/>~/Agents/&lt;agent&gt;)]
    P -- 加载 --> C[独立 Agent 运行后台<br/>package-runtime + Qwen CLI]
    R[运行中心<br/>Runtime] -- 创建 Run --> E[执行器 / Runner] -- 消费同一包 --> P
    O[运维中心<br/>Ops] -- 读取运行事实 --> F[(事件 / Usage / 审计)]

    D -. 共享 /api/v1 控制面 .- R
    R -. 共享 /api/v1 控制面 .- O
```

> 三个 Web 中心的「可单独启动」是**部署与故障域解耦**，不是复制三份数据或三套权限：它们共享版本化 API、统一 IAM 和对象模型。

### 2.1 定义中心（Definition）

**职责**：环境与工具配置、Agent 开发模式、Agent 定义、开发测试、结果回放与运行包发布。

| 能力 | 说明 |
| --- | --- |
| Provider／模型管理 | 维护「怎么连」（Provider 连接与鉴权）与「是什么、能干什么」（Model 身份、能力、默认生成参数）两级归属；凭证仅密文入库 |
| 工具注册 | REST、MCP（stdio／HTTP／SSE）工具注册、版本、试运行与文件化调用留痕 |
| Skill 管理 | 上传、校验、版本、绑定、原子同步与漂移检测 |
| RAG 知识库 | 多文件上传、五类切分、全库快照索引、停止索引、Embedding 配置重建、多库检索、工具与 Python Skill 封装 |
| Agent 定义 | 草稿编辑、配置版本、绑定模型／工具／Skill、生成参数「模型默认 ⊕ Agent 覆盖」 |
| 开发测试 | 在定义中心内直接发起测试会话；可选执行档位 **快速／完整**（压低或保留工具／轮次预算），查看结构化调用链 |
| 发布 | 版本化发布为不可变 Agent Package，支持激活与回滚 |

**边界**：不直接执行正式 Run，不向草稿暴露生产凭证。

![定义中心 定义模型](files/定义中心-测试.png)

### 2.2 运行中心（Runtime）

**职责**：面向最终用户的 Agent 与会话运行，采用「单 Agent 专属工作台」布局（左侧功能与任务区、中间对话主区、右侧本地目录与工具区；两侧栏可**完全隐藏**，问答区顶栏一键恢复）。

| 能力 | 说明 |
| --- | --- |
| Agent 中心 | 列出当前租户有权访问、包状态为 `READY`/`ACTIVE` 的 Agent；选择 Agent 发起或继续会话 |
| 对话运行 | 每轮创建 Run，SSE 增量推送文本与工具状态，支持取消与显式重试 |
| 会话恢复 | 通过显式 `session_id` 映射恢复上下文，不使用「最近会话」代替 |
| 临时切换模型／底座 | 会话内可临时选择本次 Run 的模型与执行底座（`qwen_cli`／`direct_llm`），写入本次 Run 快照，**不改动已发布 Package** |
| 调用链回放 | 执行中实时展示过程摘要与调用链；已完成的回复双击「ASSISTANT」标题可恢复查看调用历史详情 |
| 审批 | 高风险操作转为人工审批，运行中心引导跳转审批中心并在通过后「继续执行」 |
| 工作目录 | 只读浏览智能体工作区文件，支持文本原位预览与下载 |
| 嵌入工作台 | 无壳 URL `/run/embed/agents/{agentId}`（可选 `?conversationId=`）；复用会话 Cookie，未登录回跳原 URL；无跨中心主导航 |
| 系统风格 | 顶栏可切换蓝底（`theme-azure`）／白底（`theme-light`），偏好写入 `localStorage` |

**嵌入示例**（同源已登录或先登录）：`https://<host>/run/embed/agents/<agentId>?conversationId=<可选>`

**边界**：不展示默认完整开发报文，不直接扫描未授权目录；嵌入页不做跨站匿名令牌。

### 2.3 运维中心（Ops）

**职责**：以运行事实为依据，做整体控制台、运行证据、用量统计与审计。

| 能力 | 说明 |
| --- | --- |
| 概览 | 运行总量、成功率、活跃 Run、审批与用量关键指标 |
| 运行证据 | 按 Run 下钻查看事件时间线、调用记录与关联文件证据 |
| 用量统计 | Web 调用次数、Token、状态、时延；Mock 用量单独展示 |
| 审计日志 | 记录 `user`/`runner`/`gateway`/`system` 等主体对资源的授权与执行结果 |

**边界**：只读，不改变运行结果，不绕过文件访问权限，不可查看密钥明文。
 

![运维中心 运行工作区](files/运行中心-运行.png)

### 2.4 独立 Agent 运行后台（package-runtime）

**职责**：加载单个 Agent 包，交互接收 Prompt，调用 Qwen Code 与本地 Skill／工具。

- **形态**：目录＋文件＋本地启动入口（`bin/agent.sh` 与纯标准库 CLI `bin/aos_agent.py`），**不依赖三个 Web 中心、平台数据库或消息队列**。
- **可移植性**：包内包含定义、项目指令、非敏感配置、工具描述、协议适配器、Skill、测试与版本元数据；**不携带**明文密钥、其他租户数据、模型权重与宿主机沙箱策略。
- **可扩展性**: 支持提供命令行接口，实现能力的扩展与业务的定制。

---

## 3. 系统架构

### 3.1 分层架构

AOS 采用控制面／执行面分离的四层架构：

```mermaid
flowchart TB
    subgraph U[访问层]
        WEB[三中心 Web 前端<br/>Runtime / Definition / Ops]
        CLI[独立 Agent 运行后台<br/>Qwen Code CLI]
    end

    subgraph C[控制面 · /api/v1]
        API[FastAPI 控制面<br/>认证 / RBAC / CSRF / SSE]
        DEF[定义服务<br/>Provider / Model / Agent / Tool / Skill / Package]
        RUN[运行服务<br/>Conversation / Run / Attempt / Approval]
        OPS[运维服务<br/>证据 / Usage / Audit]
    end

    subgraph E[执行面]
        EXEC[后台异步执行器 / Runner]
        GW[Model Gateway<br/>短期令牌换上游凭证]
        APPROVAL[审批代理<br/>Hook 内同步等待决定]
        MOCK[独立 Mock LLM]
        SBX[Qwen 沙箱 / dev_host 引擎]
        RAGW[RAG Worker<br/>全库索引与版本激活]
    end

    subgraph D[持久化与基础设施]
        DB[(PostgreSQL 16 / 预览 SQLite)]
        FS[(事件文件事实源 + Agent 工作区)]
        REDIS[(Redis · Compose 可选)]
    end

    WEB --> API
    API --> DEF
    API --> RUN
    API --> OPS
    RUN --> EXEC
    EXEC --> GW
    EXEC --> APPROVAL
    EXEC --> SBX
    SBX --> MOCK
    EXEC --> FS
    DEF --> FS
    API --> DB
    EXEC --> DB
    RAGW --> DB
    RAGW --> FS
    GW --> DB
```

### 3.2 单进程多角色

控制面与执行面在开发／预览环境可合并到单个 FastAPI 进程中，由 `AOS_SERVICE_ROLE` 决定进程角色：

| 角色 | 默认端口 | 职责 |
| --- | ---: | --- |
| `api` | 8000 | 控制面 `/api/v1`；预览时内嵌 `/mock` |
| `gateway` | 18080 | 模型网关：以短期令牌换取真实上游凭证，采集原始报文 |
| `approval` | 18081 | 审批代理：在 Hook 内等待并返回明确的允许／拒绝 |
| `mock` | 18082 | 独立 Mock LLM（OpenAI 兼容，用于无 Qwen/Docker 环境验证） |
| `rag_worker` | 无 | RAG 全库索引常驻 Worker：持续领取数据库队列任务，不暴露 HTTP |

RAG Worker 不需要随每个任务手工启动。它在系统启动时运行一次，持续轮询并处理后续索引；任务状态保存在数据库中，进程重启后可继续领取仍处于 `QUEUED` 的任务。`RUNNING` 任务支持协作停止，取消不会激活不完整索引。

技术上可以把 Worker 轮询嵌入 FastAPI 生命周期，与 Run Executor 共用后台进程；当前实现选择独立进程，以避免 `--reload` 或多实例启动产生重复 Worker，并隔离长时间 Embedding 调用、崩溃恢复和数据库锁竞争。生产环境继续使用独立 `rag_worker` 服务；若未来增加内嵌模式，必须同时处理多实例互斥、优雅停止和任务对账。



独立后台的模型接入为本地模式：`direct_upstream`（`AOS_MODEL_BASE_URL` + `AOS_MODEL_API_KEY`，非平台治理）或 `managed_gateway`（`AOS_GATEWAY_URL` + `AOS_MODEL_API_KEY`，本地受控凭证）。

### 3.3 Docker 沙箱隔离与执行引擎

智能体不只返回文本，还会通过工具改文件、跑命令、访问网络。AOS 把这类动作视为**不可信执行**，生产路径用 Docker 把「整段 Qwen CLI」关进沙箱，而不是让模型进程直接长在宿主机上。

**生产为什么用 Docker**

- Runner 通过宿主机 Docker socket 启动 whole-CLI 沙箱（镜像 `ghcr.io/qwenlm/qwen-code:0.26.4`，以 `sha256:` digest 锁定），不在容器内再跑 Docker daemon。
- 沙箱提供文件系统与网络边界，工作区按租户／Agent 挂载；上游密钥不进沙箱，只经 Model Gateway 用短期令牌换入。
- System Hook（PreToolUse 失败关闭）与资格探针在同一锁定环境内生效，版本与行为可复现。

**不用 Docker（宿主直跑）会怎样**

| 问题 | 说明 |
| --- | --- |
| 无隔离 | 工具／Shell 权限接近 Runner 进程账号，误触或越权可直接影响宿主机 |
| 多租户难兜住 | 仅靠目录约定约束，进程一旦越界难以防跨租户读写 |
| 易旁路安全门禁 | 关闭沙箱、`yolo`、无 Hook 宿主进程都会破坏「失败关闭」 |
| 难复现／难验收 | 各机 Node／Qwen／依赖不一致；规范不承认无沙箱路径为验收通过 |

**可插拔执行底座（`execution_backend`）与三条引擎（`execution_engine`）**

用户／Package 可选择编排实现（定义中心测试页下拉；`GET /api/v1/execution-backends`）：

| 底座 | 说明 |
| --- | --- |
| `qwen_cli`（默认） | 经 Qwen Headless 做 Agent 循环（工具／工作区／Hook）；再按环境落到下方引擎 |
| `direct_llm` | 平台签发短期令牌后经 Gateway **单次**透传 chat/completions；**无工具、无 Qwen、无沙箱** |

领取 Run 后，若底座为 `qwen_cli`（或未指定），再按环境选择引擎；界面以 `MOCK`／`DEV-HOST`／沙箱／`direct_llm` 区分：

| 引擎 | 何时使用 | Docker | 说明 |
| --- | --- | --- | --- |
| `mock_embedded` | 默认预览：未开 `dev_host`、也未 `AOS_QWEN_REQUIRED` | 不需要 | 内嵌剧本，不调上游；用于无 Qwen／无 Docker 验控制面 |
| `dev_host` | `AOS_ENV=development` 且显式 `AOS_DEV_HOST_EXECUTION=true`，模型为非 Mock | 不需要 | 宿主直跑 Qwen 联调真实上游；Hook 仍强制；**非验收、生产严禁** |
| `qwen_headless`（沙箱） | 生产：`AOS_QWEN_REQUIRED=true`，探针通过 | **需要** | 唯一生产／验收执行路径 |
| `direct_llm` | 快照 `execution_backend=direct_llm` | 不需要 | 文本透传；诚实标记无沙箱 |

因此：本地可以没有 Docker（Mock、`dev_host` 或 `direct_llm`）；**生产验收路径仍须 Docker 沙箱 + `qwen_cli`**。不得以关闭沙箱或宿主进程冒充生产执行。

### 3.4 一次运行的完整链路

从「用户点运行／测试」到「最终结论」，会穿过多层执行环境（直连聊天产品通常只有「前端 → 模型」）：

| 环节 | 环境 | 做什么 |
| --- | --- | --- |
| 1 | 浏览器（定义中心测试／运行中心会话） | 提交 Prompt；轮询 Run 状态与调用链；SSE 订阅事件 |
| 2 | 开发代理（Vite `:3000`） | `/api` 转到控制面 `:8000`（生产由 nginx 反代） |
| 3 | 控制面 FastAPI | 鉴权／CSRF／幂等；创建 Conversation + Run + Attempt（`QUEUED`） |
| 4 | 后台执行器 | 领取 Run；判定引擎（Mock／`dev_host`／沙箱）；探针、物化 Release、签发短期令牌 |
| 5 | Qwen Headless（宿主或沙箱内） | Agent 循环：规划 → 多次调模型 → 可能调工具；Prompt 经 stdin |
| 6 | Model Gateway（常与 API 同进程） | 校验短期令牌；内存解密上游 Key；转发 `/v1/chat/completions` |
| 7 | 上游模型（如 DeepSeek） | 每次 chat completions 推理（一轮用户提问常对应**多次**上游调用） |
| 8 | Hook／Node（有工具时） | PreToolUse 失败关闭；高风险走审批代理 |
| 9 | 事件事实源 + 前端时间线 | 持久事件边读边写；界面按 DB／SSE 推进；终态后出结论 |

```mermaid
sequenceDiagram
    participant W as 浏览器（运行／测试）
    participant A as 控制面 /api/v1
    participant X as 执行器
    participant G as Model Gateway
    participant Q as Qwen Headless
    participant U as 上游模型
    participant H as 审批 Hook / 代理

    W->>A: POST runs 或 agents/{id}/tests
    A->>A: Package 快照 + 幂等 → QUEUED
    A-->>W: 201 Run
    X->>A: 领取 Run
    X->>X: 探针 / 物化 Release / 短期令牌
    X->>Q: 启动 Headless（stdin Prompt）
    loop Agent 多轮
        Q->>G: 短期令牌 + chat/completions
        G->>U: 注入上游 Key 转发
        U-->>G: 流式／JSON 响应
        G-->>Q: 透传
        opt 工具调用
            Q->>H: PreToolUse
            H-->>Q: allow / deny
        end
        Q-->>X: stream-json（边读边写持久事件）
        A-->>W: SSE／轮询看到调用链推进
    end
    X->>A: 终态（单 Attempt 单终态）
```

**体感耗时大致分布（`dev_host` 联调）**：固定前置（探针／物化／令牌）通常亚秒～1 秒；墙钟大头在 **Qwen 多轮 + 上游推理（及工具）**；定义中心「快速」档通过降低 `--max-tool-calls`／`--max-session-turns` 压缩联调时间。持久事件不含逐字 `assistant.delta`，避免千级落盘拖住终态。

### 3.5 关键运行机制

| 机制 | 说明 |
| --- | --- |
| Run 状态机 | 活跃态 `QUEUED / STARTING / RUNNING / WAITING_APPROVAL / CANCELLING`；终态 `SUCCEEDED / FAILED / TIMED_OUT / CANCELLED / BLOCKED / UNCERTAIN` |
| 事件事实源 | 事件先落文件（append-only）+ 复算校验，再投影 DB；序号在同一 Run 内单调且不分叉 |
| SSE 重放 | 支持 `Last-Event-ID`，序号不匹配返回 409 强制重新对齐 |
| 幂等 | 写接口支持 `Idempotency-Key`，同键同请求哈希返回既有结果，不同哈希拒绝 |
| 取消 | 标记 `CANCELLING` → 执行点检查 → `run.cancelled`，不回滚已产生的副作用 |
| 重试 | 有副作用的任务不自动重放；仅 `FAILED / TIMED_OUT / BLOCKED` 支持显式重试 |
| 对账 | 启动时扫描非终态 Run，无活跃执行权则标记 `UNCERTAIN`，须先对账 |
| 令牌 | 短期模型／Hook 令牌只存 SHA-256(pepper+token)，绑定 Attempt/Provider/Model，运行时 `settings.json` 的 `baseUrl` 强制钉到 Gateway |
| 跨进程协调 | 生产 PostgreSQL 行锁；SQLite 预览用写事务，保证事件序号不分叉 |

---

## 4. 目录结构

工作区根为 `f:\12-PROGRAM\AOS`，实际代码仓库在 `app/` 子目录；`mydoc/` 存放设计文档。**所有构建、测试命令均在 `app/` 目录下执行。**

```text
f:\12-PROGRAM\AOS
├── AGENTS.md                     项目说明（面向 AI 编码代理）
├── mydoc/                        设计文档
│   ├── AOS_MVP_系统生成实施规范.md      权威契约文档
│   ├── 基于_Qwen_Code_CLI_的智能体平台设计.md  总体设计（上位文档）
│   ├── 智能体底层技术栈分析对比.md
│   └── AOS_intro.md              本文
└── app/                          代码仓库
    ├── index.html / definition.html / ops.html  三入口多页应用
    ├── backend/                  FastAPI 后端
    │   ├── app/
    │   │   ├── main.py           应用装配、路由挂载、启动对账
    │   │   ├── config.py         Settings（AOS_* 环境变量）
    │   │   ├── db.py             Peewee 连接、DB_LOCK、写事务
    │   │   ├── models.py         Peewee 数据模型（核心 DDL 子集）
    │   │   ├── security.py       会话／CSRF／凭证加密／短期令牌
    │   │   ├── events.py         EventStore（文件事实源 + DB 投影）
    │   │   ├── executor.py       后台 asyncio Run 执行器
    │   │   ├── qwen.py           Qwen Headless 适配（argv/env/退出码映射）
    │   │   ├── rag_*.py          RAG 切分、向量、索引、检索、工具授权与 Skill
    │   │   ├── rag_worker.py     常驻 RAG 索引 Worker
    │   │   ├── mock_llm.py       OpenAI 兼容 Mock LLM
    │   │   ├── run_summary.py    调用链/过程摘要构建（build_trace）
    │   │   ├── errors.py         统一错误码与处理
    │   │   ├── seed.py / seed_dev.py  种子数据
    │   │   ├── routers/          auth agents runs providers tools skills
    │   │   │                     gateway approvals approval_proxy
    │   │   │                     mock_service ops
    │   │   ├── runner/           独立 Runner 主循环
    │   │   └── ops/              doctor / drain / restore_check
    │   ├── migrations/           Alembic 迁移（0001 基线 → 0004 RAG 待重建配置）
    │   └── tests/                unittest（test_mvp、dev_host、安全等）
    ├── src/                      三中心 React 控制台
    │   ├── pages/define/         Agents Providers Tools Skills Packages TestConsole
    │   ├── pages/run/            Agents AgentWorkbench Conversations Runs Approvals
    │   ├── pages/ops/            Overview Runs Usage Audit
    │   ├── components/ui/        shadcn/ui 基础组件
    │   ├── components/{layout,mc,run}/
    │   └── lib/                  api / auth / format / generation / utils
    ├── package-runtime/          独立 Agent 运行后台
    │   ├── bin/aos_agent.py      纯标准库 CLI
    │   ├── bin/agent.sh          本地启动入口
    │   ├── schemas/agent.schema.json   Agent Schema（Draft 2020-12）
    │   ├── adapters/rest_mcp_server.cjs REST→stdio MCP 适配器
    │   ├── examples/weather-agent/     示例运行包
    │   └── tests/                CLI 退出码、Schema digest、MCP 适配器
    ├── sandbox/                  Qwen 沙箱
    │   ├── Dockerfile
    │   ├── hooks/                System Hook（pre/post tool use，fail-closed）
    │   ├── probe/                Hook 资格探针
    │   └── settings/             settings.json 模板
    ├── acceptance/               run_acceptance.py（PASS/FAIL/SKIP 如实报告）
    ├── deploy/                   前端 Dockerfile 与 nginx.conf
    ├── scripts/                  e2e_preview.py；latency_probe.py（多用例延迟探测）
    ├── Dockerfile                平台动态预览镜像
    ├── docker-compose.yml        生产基线
    └── Makefile                  全部运维入口
```

---

## 5. 技术栈

### 5.1 版本锁定

| 组件 | 锁定值 | 说明 |
| --- | --- | --- |
| Qwen Code CLI | `0.26.4` | 禁止 `latest`/preview/nightly；配置渲染器与事件解析器按版本适配 |
| Node.js | `20+`（前端）／`22.x`（沙箱） | Qwen 0.26.4 要求 `>=22.0.0` |
| Python | `3.12.x` | 后端与独立 CLI |
| PostgreSQL | `16.x` | 主数据、执行队列、授权与统计投影 |
| Redis | `7.x` | 协调锁、限流和 Pub/Sub，不是事实源 |
| 沙箱镜像 | `ghcr.io/qwenlm/qwen-code:0.26.4` | 以 `sha256:` digest 锁定；不使用禁用 Hook/MCP/Skill 的 `tools.executionSandbox` 模式 |
| 部署 | Linux x86_64 + Docker Compose | MVP 单控制面节点、单 Runner 节点、共享持久卷 |

### 5.2 后端

- **Python 3.12 + FastAPI**：控制面、认证、RBAC、CSRF、REST、SSE、审批 API。
- **Peewee**：业务持久层（`models.py`）。
- **Alembic / SQLAlchemy**：仅用于迁移（SQLAlchemy 仅作 Alembic 运行库，业务层用 Peewee）。
- **httpx**：网关与上游调用；**标准库 `unittest`** 为唯一测试框架（无 pytest 依赖）。
- 数据库在预览/测试默认 SQLite（`./data/aos-preview.db`，非生产方案），生产为 PostgreSQL 16。

### 5.3 前端

- **React 19 + TypeScript + Vite 7**：三入口多页应用，由 `VITE_CENTER` 选择构建目标（`runtime` / `definition` / `ops`）。
- **Tailwind CSS 3 + shadcn/ui**（Radix UI）：`src/components/ui/` 为源码，保持既有风格。
- **react-router 7**：路由；**react-hook-form + zod**：表单与校验。
- `@` 别名指向 `src/`；npm scripts：`dev`、`build`、`build:definition`、`build:runtime`、`build:ops`、`check`（`tsc -b`）、`lint`、`preview`。

### 5.4 独立 CLI 与沙箱

- **独立 CLI**（`package-runtime/bin/aos_agent.py`）：纯 Python 3.12 **零第三方依赖**；诊断写 stderr 不污染 JSONL；退出码遵循规范 6.4。
- **MCP 适配器**：Node.js CommonJS（`.cjs`），把 REST 工具暴露为 stdio MCP。
- **System Hook**：Node.js（`.cjs`），`PreToolUse` 失败关闭；PostTool 记录证据。

---

## 6. 运行与维护

以下命令均在 `app/` 目录执行。演示账号：`admin` / `AOS-demo-2026!`。

**建议固定 `AOS_CREDENTIAL_KEK`**：未显式设置时开发重启会轮换进程内随机 KEK，已存上游密钥会解不开，需到定义中心重新保存 API Key。

### 6.1 最终本地启动（Agent + RAG，推荐）

以下以当前 worktree 为例；其他环境只需修改 `$app`。需要启动一次 RAG Worker，而不是每个索引任务都执行一次。API、Worker 与前端三个终端均需保持运行。

```powershell
# 公共路径与共享配置：API 和 Worker 必须使用相同数据库、数据目录与 KEK
$app = "E:\Users\zhenggsh\orca\workspace\AOS\add-rag\app"
$env:AOS_DATABASE_URL = "sqlite:///$app/data/aos-preview.db"
$env:AOS_DATA_ROOT = "$app/data/agent-data"
$env:AOS_TOKEN_PEPPER = "local-test-pepper-0123456789abcdef"
$env:AOS_CREDENTIAL_KEK = "local-dev-kek-do-not-use-in-production"
$env:AOS_SESSION_SECRET = "local-test-session-0123456789abcdef"
$env:AOS_MOCK_LLM_ENABLED = "true"
```

```powershell
# 终端 1 · API：先执行真实 Alembic 迁移，再启动 API 与 Run Executor
cd "$app\backend"
$env:AOS_EXECUTOR_ENABLED = "true"
$env:AOS_DEV_HOST_EXECUTION = "true"       # 仅本机联调；纯 Mock 可设为 false
$env:AOS_QWEN_VERSION = (qwen --version).Trim()
$env:AOS_QWEN_REQUIRED = "false"           # dev_host 与 QWEN_REQUIRED=true 互斥
python -m app.migrate
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

```powershell
# 终端 2 · RAG Worker：启动一次并常驻，后续索引任务自动领取
# 在新终端中重新执行上面的公共路径与共享配置，然后：
cd "$app\backend"
$env:AOS_EXECUTOR_ENABLED = "false"
python -m app.rag_worker
```

```powershell
# 终端 3 · 前端：三中心共用同一 Vite 服务，不固定 VITE_CENTER
cd $app
Remove-Item Env:VITE_CENTER -ErrorAction SilentlyContinue
npm run dev -- --host 127.0.0.1 --port 3000
```

访问：

| 功能 | 地址 |
| --- | --- |
| 定义中心知识库 | http://127.0.0.1:3000/define/knowledge-bases |
| Provider 与模型 | http://127.0.0.1:3000/define/providers |
| 运行中心 Agent | http://127.0.0.1:3000/run/agents |

Worker 没有任务时会持续等待，不需要重复启动。停止 Worker 后，新建索引会保持 `QUEUED`；重新启动后会自动领取。修改 Worker 代码后需要重启该进程。Compose 生产基线已包含 `aos-rag-worker`，由 Compose 统一管理，无需手工另开终端。

### 6.2 联调真实模型（本机有 qwen、无 Docker）

`AOS_QWEN_VERSION` 须与 `qwen --version` 一致。若本机 `qwen` 不在默认 PATH，把安装目录的 `bin` 加进 PATH（Windows 常见：`%LOCALAPPDATA%\qwen-code\bin`）。启动后若密钥曾因 KEK 轮换失效，到定义中心重新保存一次上游 API Key；页面应显示 `DEV-HOST`。

```powershell
# 终端 1 · 后台（热重载，改代码自动重启）
$env:AOS_CREDENTIAL_KEK = "local-dev-kek-do-not-use-in-production"
$env:AOS_DEV_HOST_EXECUTION = "true"
$env:AOS_QWEN_VERSION = "0.30.0"   # 改成 qwen --version 的实际输出
$env:Path = "$env:LOCALAPPDATA\qwen-code\bin;" + $env:Path
python -m uvicorn app.main:app --app-dir backend --reload --port 8000

# 终端 2 · 前台
npm run dev
```

**无热重载启动（推荐跑长测／延迟探测）**：`--reload` 在长 Run 中途改文件时可能卡死连接；压测或连续真实模型测试可去掉 `--reload`：

```powershell
$env:AOS_CREDENTIAL_KEK = "local-dev-kek-do-not-use-in-production"
$env:AOS_DEV_HOST_EXECUTION = "true"
$env:AOS_QWEN_VERSION = "0.26.3"
$env:Path = "$env:LOCALAPPDATA\qwen-code\bin;" + $env:Path
python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000
```

**定义中心测试**：可选**执行底座**（`qwen_cli`｜`direct_llm`）与 **Qwen 档位**「快速／完整」（仅 `qwen_cli` 有意义；`execution_profile`：`quick`｜`full`）。

**可选：多用例延迟探测**（需已按上文开好 `dev_host` 后台）：

```powershell
python scripts/latency_probe.py --cases text,math,stock --profile quick --timeout 480 --json-out data/latency-report.json
```

### 6.3 独立 Agent 包（不依赖 Web）

在已发布的 Agent 包根目录执行：

```powershell
python bin/aos_agent.py doctor
python bin/aos_agent.py run --stdin --output jsonl
python bin/aos_agent.py chat
```

### 6.4 构建静态包（交付／nginx，日常调试不用）

```powershell
npm run build:definition   # → dist-definition/
npm run build:runtime      # → dist-runtime/
npm run build:ops          # → dist-ops/
```

### 6.5 查问题看哪里

| 场景 | 看哪里 |
| --- | --- |
| 接口报错、登录、凭证 | 后台终端输出 |
| 页面／编译／代理 | 前台终端输出 |
| 某次 Run 过程 | 运维中心「运行证据」，或 `data/agent-data/.../runs/<Run>/events.jsonl` |
| 工具调用细节 | 同 Agent 下 `logs/tools/...` |
| 谁改了配置／审批 | 运维中心「审计」 |

---

## 7. 数据结构

### 7.1 存储策略

- **可移植约束**：UUID 以 36 字符字符串存储；JSON 以文本存储（自定义 `JSONField`）；枚举由应用层保证 CHECK 语义；时间统一存 naive UTC，输出转 RFC 3339。
- **双载体分工**：Agent 包、测试记录、工具日志与运行证据以**文件**为可迁移载体；**数据库**用于企业索引、权限、统计和检索。独立后台只依赖前者。
- **事实源原则**：运行事件先写 append-only 文件事实源，再投影到 `run_event`；DB 不替代 Qwen 私有会话存储。

### 7.2 核心表一览（24 张）

| 分层 | 表 | 关键字段与说明 |
| --- | --- | --- |
| 租户与身份 | `tenant` | `slug`、`name`、`status` |
| | `app_user` | `username`、`password_hash`、`oidc_issuer`/`oidc_subject`（预留 SSO） |
| | `tenant_membership` | 复合主键 `(tenant, user)`，`roles`（JSON 数组） |
| | `auth_session` | `token_hash`、`csrf_hash`、`expires_at`、`ip_hash`（HttpOnly 会话） |
| 模型接入 | `provider` | 「怎么连」：`kind`、`base_url`、`auth_type`、`default_headers`、`proxy`、`timeout_ms`、`max_retries`、`default_wire_api` |
| | `provider_credential` | 上游密钥**仅存密文**（`ciphertext`），另有 `encryption_key_id`、`key_fingerprint`、`env_key`；读接口永不回显 |
| | `model` | 「是什么」：`model_id`、`display_name`、`protocol`、`wire_api`、`capabilities`、`context_window`、`sampling`（默认生成参数）、`pricing` |
| 定义 | `tool_definition` | 版本化：`tool_id`、`version`、`type`（rest/mcp_stdio/mcp_http/mcp_sse）、`risk`（L0–L3）、`definition_digest` |
| | `skill` / `skill_version` | Skill 与版本：`archive_digest`、`validation_status`、`validation_report` |
| | `agent` | 草稿与指针：`draft_config`、`config_version`、`current_package_version/digest`、`status`、`resource_version` |
| | `agent_package` | 不可变包：`package_version`、`package_digest`、`state`、`release_path`、`config_snapshot`（冻结快照） |
| 运行 | `conversation` | 会话：`agent`、`owner_user`、`title`、`origin` |
| | `conversation_qwen_session` | 会话↔Qwen 映射：`qwen_session_id`、`bound_run`、`cli_version` |
| | `run` | 运行：`state`、`config_snapshot`、`execution_engine`、`is_mock`、`side_effects`、`current_attempt_no` |
| | `run_attempt` | 尝试：`attempt_no`、`state`、`runner_id`、`qwen_exit_code`、`mapped_exit_code`、`retry_of_attempt` |
| | `run_event` | 统一事件：`sequence`、`event_id`、`event_type`、`occurred_at`、`payload`、`terminal`、`envelope` |
| | `approval` | 审批：`tool_use_id`、`risk`、`state`、`canonical_input_hash`、`expires_at`、`consumed_at`（原子消费一次） |
| | `model_token` | 短期令牌：只存 `token_hash`，`purpose`（model/hook），绑定 `attempt`/`provider`/`model_db` |
| 运维 | `audit_log` | 审计：`actor_type`、`action`、`resource_type/id`、`request_id`、`outcome` |
| | `tool_call_log` | 工具调用留痕：`tool_call_id`、`status`、`origin`、`canonical_input_hash`、`evidence_path` |
| | `tool_test_call` | 定义中心试运行记录：`tool_definition_id`、`input`、`status` |
| | `usage_ledger` | 用量：`input_tokens`、`output_tokens`、`cached_tokens`、`cost_microunits`、`gateway_request_id` |
| | `idempotency_record` | 幂等：`(tenant, actor_key, route_key, idempotency_key)` 唯一，`request_hash`、`response_body` |

### 7.3 核心对象层级

```text
平台
└── 租户 Tenant
    ├── 用户 User / 角色 Roles
    ├── Provider / Credential / Model
    └── Agent
        ├── 工作区 Workspace
        ├── 版本 AgentConfigVersion / AgentPackage（不可变快照）
        ├── 工具绑定 ToolBinding / SkillBinding
        └── 会话 Conversation
            └── 运行 Run
                ├── 尝试 RunAttempt
                ├── 事件 RunEvent
                ├── 审批 Approval
                └── 用量 UsageLedger
```

所有业务对象均带 `tenant_id`；跨租户共享内容使用独立 `platform` 作用域，经显式授权发布给租户。

### 7.4 角色（RBAC）

`tenant_admin`（租户管理员）、`agent_developer`（智能体开发者）、`agent_publisher`（发布者）、`agent_user`（普通使用者）、`approver`（审批人）、`ops_viewer`（运维只读）、`auditor`（审计员）。

### 7.5 生成参数：模型默认 ⊕ Agent 覆盖

生成参数采用两层级合并，来源标记区分 `inherit`（继承模型默认或系统内置默认）与 `override`（Agent 覆盖）：

| 参数 | 允许范围 | 系统内置默认 |
| --- | --- | --- |
| `temperature` | 0.0 – 2.0 | 0.2 |
| `top_p` | (0, 1.0] | 0.95 |
| `max_tokens` | 1 – 131072 | 4096 |
| `timeout_ms` | 1000 – 600000 | 120000 |
| `max_retries` | 0 – 3 | 1 |

模型未声明项回退系统内置默认；Agent 覆盖项优先。发布时计算「生效值 + 来源标记」写入 `package.config_snapshot`（`generation_effective` / `generation_sources`），实现行为冻结与摘要追踪。

---

## 8. 安全红线（摘要）

- API Key 不进入 Release、前端、Qwen 配置或普通日志；**密钥接口不得回显**。
- Prompt 通过 stdin 传递；**不修改 Qwen 私有 JSONL**。
- 审批 Hook **失败关闭**；审批决定由绑定的 Hook/执行器**原子消费一次**。
- 有副作用的任务**不自动重放**；`UNCERTAIN` 状态必须先对账。
- 不得通过 `yolo` 模式、关闭沙箱或无沙箱宿主进程绕过执行安全；唯一例外是规范 7.8 的 `dev_host` 开发引擎（仅联调，非验收路径，生产严禁）。
- 生产要求：`AOS_QWEN_REQUIRED=true`、`AOS_MOCK_LLM_ENABLED=false`、沙箱镜像以 `sha256:` digest 锁定、`AOS_HOST_DATA_ROOT` 为宿主机绝对路径并同路径挂入 Runner。
- 跨进程 Run 写入由 PostgreSQL 行锁协调（SQLite 预览用写事务），事件序号不得分叉。
