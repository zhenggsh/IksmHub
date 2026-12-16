# OBA 系统介绍

> 对应系统版本：`0.1.0`  
> 运行形态：首期本地试点。模拟业务数据标记为 `mc`，不代表已接通现网 OSS。

## 1. 系统名称

**OBA（OSS based Agent）**，中文名为**基于 OSS 的 Agent 原生网络运维支撑系统**。OSS 是运营支撑系统（Operations Support System）。OBA 在既有 OSS 数据和接口之上组织运维任务，让 Agent 负责规划、调用工具和验证结果，由运维人员监督关键决策。

长远目标覆盖手机移动网（C）、家庭宽带（H）和企业专线（B）。首期从业务平台管理域切入，聚焦**网络监控、质量分析、问题定位定界、网络操作管控**。四类场景是试点范围，不等同于四类均已完成验收，进度以 [OpenSpec 任务清单](../openspec/changes/archive/2026-11-29-add-oba-agent-platform/tasks.md) 为准。

## 2. 开发背景

既有 OSS 已具备资源、故障、性能、工单、巡检等数据与接口，但运维人员通常要跨系统查数、对照证据并判断下一步。业务平台管理域的平台类型和厂家较多，处置经验不容易复用，已有单点智能化能力也难以直接形成跨系统闭环。

OBA 将常用查询能力包装成标准工具，将运维流程组织成可复用技能，让人能从工作台发起任务、查看证据和执行轨迹，并在需要时接手。项目对齐中国移动 `2+5+N`、TM Forum ODA 的组件化方向，服务自动驾驶网络（ADN）目标；不重建 OSS 采集和资源底座，不替换既有网管模块，也不承载网络实时控制面。

## 3. 开发原则

| 原则 | 在 OBA 中的含义 |
| --- | --- |
| Agent 原生、人在环 | 以任务为工作单元，组织感知、规划、调用、观察、验证和闭环。关键决策由人确认，现网高危操作只能由既有审批和金库体系执行。 |
| 复用 OSS、能力即工具 | 通过统一能力注册表管理 REST 和 MCP 查询能力；前台与模型均不直连 OSS，模型只能提交候选请求。 |
| 严格识别参数 | 必填对象缺失或有歧义时，交互任务追问、自动任务待人工澄清；不猜测、不透传原始文本。 |
| 契约与规范先行 | 业务规则和数据契约各有权威来源，通过 OpenSpec 管理规格、设计、任务与实现。TypeScript 贯穿全栈，核心逻辑优先使用纯函数。 |
| 信封与门禁分工 | 大结果以摘要和受控引用返回，读取引用时重新鉴权。输出门禁检查版本、数据状态和内容合规，不能替代调用前授权。 |
| 可追溯、分阶段交付 | 保留任务轨迹、证据来源及调用审计；先用模拟数据验证闭环，再在授权环境联调，不能把模拟验证当成现网接通。 |

## 4. 系统架构

```mermaid
flowchart LR
    User["运维人员"]
    Workbench["OBA 工作台<br/>业务看板、Agent 中心、能力目录"]
    API["OBA HTTP API<br/>身份解析、工作台接口、结果信封"]
    Poll["定时告警轮询"]
    Agent["Agent 编排<br/>全局助手 → 场景智能体 → 技能包 → 工具"]
    LLM["LLM 网关<br/>提示词、知识检索、结构化候选请求"]
    Gateway["能力网关<br/>能力登记、调用前授权、限流、脱敏、审计"]
    Adapter["REST / MCP 客户端适配"]
    OSS["OSS 接口<br/>当前使用模拟传输"]
    Data["数据与契约<br/>领域映射、任务、证据、引用与审计"]
    Gate["输出门禁<br/>版本、数据状态、内容合规"]
    Approval["既有审批与金库系统<br/>高危操作由该体系执行"]

    User --> Workbench --> API
    API -->|"发起任务或读取回放"| Agent
    API -->|"普通看板查询，不依赖模型"| Gateway
    Poll -->|"查询已登记告警"| Gateway
    Poll -->|"告警触发任务"| Agent
    Agent -->|"提交能力请求"| Gateway
    Gateway --> Adapter --> OSS
    Agent -->|"记录轨迹与证据"| Data
    Gateway -->|"登记引用与调用审计"| Data
    Agent -->|"提交任务结果"| Gate
    Gate -->|"校验结果"| API
    Agent -.->|"模型适配已实现，未接入主链路"| LLM
    Agent -.->|"人工交接与只读核验，真实接口待联调"| Approval
```

工作台有顶部全局入口、业务页内嵌入口和 Agent 中心入口。编排层按场景匹配技能，执行技能中的步骤；普通看板从能力网关取数，不走模型。首期已实现人工触发和定时轮询，事件订阅是预留项。图中实线表示当前试点链路，虚线表示计划接入的外部协作。

当前服务端使用模拟身份和模拟 OSS；模型网关模块已实现，但服务端任务仍按技能规则执行，未调用外部模型。任务、审计、门禁记录和结果引用暂存内存；设计中规划 PostgreSQL 持久化，当前启动不需要数据库，也不能把模拟身份切换当成生产认证。

## 5. 数据结构

以下是**逻辑关系图**，用于阅读代码和接口，不是物理数据库表。字段定义以 [共享契约源码](../packages/contracts/src/) 为准，业务口径以业务方确认的契约为准。

### OSS 领域视图

```mermaid
erDiagram
    PLATFORM ||--o{ NETWORK_ELEMENT : "包含网元"
    NETWORK_ELEMENT ||--o{ MODULE : "包含模块"
    NETWORK_ELEMENT ||--o{ TOPOLOGY_LINK : "作为起点"
    NETWORK_ELEMENT ||--o{ TOPOLOGY_LINK : "作为终点"
    NETWORK_ELEMENT o|--o{ ALARM : "关联告警"
    NETWORK_ELEMENT ||--o{ METRIC_OBSERVATION : "关联指标观测"
    NETWORK_ELEMENT o|--o{ TICKET : "关联工单"
    ALARM }o--|| SOURCE_REF : "保留来源"
    METRIC_OBSERVATION }o--|| SOURCE_REF : "保留来源"
    TICKET }o--|| SOURCE_REF : "保留来源"
```

`SourceRef` 用来源系统和源记录标识支撑溯源。`DomainView` 组织平台、网元、模块与拓扑关系；`ElementEvidence` 按网元汇集关联告警、指标、工单和拓扑。告警或工单可以尚未映射到网元；映射缺失或冲突时不强行归集，也不把未关联记录当成定界证据。指标保留观测时间、时间窗、单位和适用的基线与偏差。

### Agent 任务及输出

```mermaid
erDiagram
    SCENARIO ||--o{ SKILL_REF : "引用版本化技能"
    SCENARIO }o--o{ CAPABILITY : "声明工具依赖"
    SCENARIO ||--o{ TASK : "承载任务"
    TASK ||--|| TRIGGER : "记录触发来源"
    TASK ||--o{ PLAN_STEP : "保存计划"
    PLAN_STEP }o--o| CAPABILITY : "可调用工具"
    TASK ||--o{ EVIDENCE : "归集证据"
    TASK ||--o{ CONFIRMATION : "登记人工确认"
    TASK ||--o{ TRACE_ENTRY : "记录执行轨迹"
    TASK ||--o| VERIFICATION : "记录验证结果"
    EVIDENCE }o--o| REFERENCE : "可引用受控结果"
    ENVELOPE ||--|| KEY_METADATA : "置顶元数据"
    ENVELOPE ||--o{ REFERENCE : "承载受控引用"
```

`Task` 串起触发、计划、证据、确认、验证和回放。工具调用结果通过 `Envelope` 携带摘要、数据或受控引用；`KeyMetadata` 置顶表达版本、调用状态和数据状态。涉及模拟数据时，按约定显示“相应结果示例（数据状态=mc 时使用）”；不能把数据不足或尚未核验表述为已验证通过。

## 6. 开发技术栈

| 层次 | 技术与目录 |
| --- | --- |
| 前端 | React、React Router、Vite、TypeScript；`apps/web/`。 |
| 后端 | Node.js 原生 HTTP、TypeScript、OpenAPI；`apps/server/`。当前并非 NestJS 实现。 |
| 共用契约与核心 | Zod、TypeScript 类型与纯函数；`packages/contracts/`、`packages/core/`。 |
| 编排、模型和工具 | TypeScript 任务状态机、LLM 网关模块、REST/MCP 客户端；`packages/orchestrator/`、`packages/llm/`、`packages/oss-adapters/`。 |
| 工程与部署 | npm workspaces、Vitest、GitHub Actions、Docker Compose、Nginx；部署配置在 `ops/`。 |

## 7. 启动与运维

### 本地开发

安装 Node.js 20 或更高版本。在仓库根目录安装依赖，然后分两个终端启动服务：

```powershell
npm ci
npm run dev:server  # 终端一：后端，默认端口 4000
npm run dev:web     # 终端二：前端，默认端口 5173
```

访问 [工作台](http://localhost:5173)、[后端健康检查](http://localhost:4000/healthz) 或 [OpenAPI 描述](http://localhost:4000/openapi.json)。Vite 开发代理默认指向 `localhost:4000`；若通过 `OBA_PORT` 修改后端端口，需要同步修改代理目标。

### Docker Compose 部署试点

安装 Docker 和 Compose 插件后，在仓库根目录运行：

```powershell
docker compose -f ops/docker-compose.yml up --build -d
docker compose -f ops/docker-compose.yml ps
docker compose -f ops/docker-compose.yml logs -f server
docker compose -f ops/docker-compose.yml down
```

前三行分别用于启动、查看状态和跟踪日志，最后一行仅在需要停止时执行。容器模式工作台地址为 `http://localhost:8080`，Nginx 代理 `/api/`；健康检查和 OpenAPI 从后端端口 `4000` 直接访问。不要同时启动占用 `4000` 的本地后端和容器后端。

### 巡检与发布检查

| 检查项 | 操作 |
| --- | --- |
| 服务存活 | 请求 `GET /healthz`，核对 `status=ok` 和版本。该接口只验证进程存活，不表示上游 OSS 已接通。 |
| 轮询与任务 | 查看服务日志的 `[poll]` 记录和 Agent 中心任务轨迹。`OBA_POLL_INTERVAL_SECONDS` 控制后台调度检查间隔，默认 `60`，设为 `0` 停用；场景本身另有轮询周期。 |
| 权限与门禁 | 核对能力调用审计和门禁拦截原因。运行 `npm run ci` 做类型检查、单元测试和门禁检查；用 `npm run build:web` 验证前端构建。 |
| 重启与数据保留 | 当前进程重启会丢失内存中的任务、审计、门禁记录和结果引用，不适合留存生产审计证据。 |

正式部署前需完成统一认证、OSS REST/MCP 和既有审批记录的授权联调，确认资源映射与指标口径，并落实持久化、监控告警和备份恢复。本地试点不应直接对公网或现网开放。

**进一步阅读：** [项目宪章](../CHARTER.md) · [执行约定](../AGENTS.md) · [术语表](../术语表.md) · [试点技术设计](../openspec/changes/archive/2026-11-29-add-oba-agent-platform/design.md)



## 8. 下一步设计
-接口层设置，引入TMF OpenAPI
-接口和能力的展示，如何在智能体周边，能看到OSS接口，OSS能力URL
-本体关系设计，数据结构显示
