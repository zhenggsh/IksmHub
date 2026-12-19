# 数学通（math-learning-system）系统介绍

## 一、设计背景

数学学科知识点数量庞大、层次嵌套深，传统学习方式中，学生很难系统地把握教材的知识脉络，也难以量化自己对每个知识点的掌握程度。大量学习记录停留在纸质笔记或零散文档中，无法沉淀为可统计、可分析的数据，也就无法针对薄弱环节进行有针对性的复习。

「数学通」正是为解决这一问题而设计：以**教材为主线**，将教材知识点组织为树状框架，配合图文详情的学习页面，并将学生的每次学习反馈（学习时间、学习时长、掌握程度）结构化地存储下来，最终通过统计分析帮助学生发现薄弱环节、进行持续巩固。

## 二、设计理念

1. **内容与数据分离**
   - 知识点框架（Excel）与知识点详情（Markdown）以文件形式存储，天然支持多课程、多教材的导入与替换；
   - 关系型数据库只存储"结构索引"（知识点元数据）和"学习反馈"两类核心数据，职责单一、易于维护。

2. **左树右图、联动学习**
   - 左侧树状结构呈现教材知识点的层级脉络；
   - 右侧以 Mermaid 渲染知识点的关联图与详情，支持"图形 / 原始 Markdown"两种视图，并可选只显示当前知识点或附带上下文。

3. **学习过程可量化、可反馈**
   - 学生可对每个知识点记录学习时长与掌握程度（A/B/C/D/E 五档）；
   - 所有历史反馈均被保留，形成个人学习轨迹。

4. **数据驱动复习**
   - 系统自动统计学习时长分布与掌握情况；
   - 对掌握程度较差的知识点（C/D/E）进行筛选，支持"持续学习"模式；
   - 支持随机抽取知识点进行"随机学习"，打破固定顺序的记忆依赖。

5. **前后端分离、轻量可扩展**
   - 前端 React 单页应用，后端 Express REST API，通过 JWT 认证解耦；
   - 旧版 `math-learning-system/` 子工程用 npm workspaces 统一管理，支持一键同时启动前后端；当前根目录主工程（NestJS + `web/`）使用 pnpm workspace，前后端需分别启动。

## 三、主要模块

| 模块 | 职责 |
| --- | --- |
| 教材管理模块 | 上传 xlsx 知识点框架 + md 知识点详情，解析 Excel 入库，管理教材文件 |
| 知识点学习模块 | 按教材展示知识点结构，阅读与维护知识点学习内容 |
| 智能学习模块 | 根据学习情况推荐学习内容，提供多种个性化学习模式 |
| 学习反馈模块 | 提交学习反馈（时长/掌握度/备注），查询个人反馈及知识点反馈历史 |
| 统计分析模块 | 学习情况统计、掌握情况分析、薄弱点识别与数据导出 |

### 3.1 教材管理模块

教材管理模块面向教师和管理员，用于维护系统中的教材及其知识点框架，学生可以查看教材基本信息。

- **上传教材**：上传知识点框架文件（Excel 或 CSV）以及对应的知识点详情文件（Markdown），也可只上传框架文件。
- **自动生成知识点结构**：上传后自动解析框架文件，校验知识点编号和层级格式，生成教材的知识点目录与内容索引。
- **同步与刷新**：支持一键同步所有教材，自动识别新增、修改和已移除的教材文件；也支持对单本教材单独刷新，重新读取最新的文件内容。
![教材管理](files/books.png)

- **教材维护**：支持删除不再使用的教材及其关联内容。
- **文件预览与下载**：在线查看框架文件的表格内容（含工作表信息）和详情文件的 Markdown 原文，并可将原始文件下载到本地。
- **差异核对与扩充**：对比磁盘教材文件与系统内知识点内容的差异并展示分歧报告；支持根据新文件校验并扩充知识点，也可直接编辑知识点详情内容并保存。
![教材详情](files/book_details.png)

### 3.2 知识点学习模块

知识点学习模块面向学生，提供按教材组织的阅读、检索和辅助答疑环境。

- **知识点目录导航**：选择教材后按层级树状展示知识点框架，支持节点定位、展开与折叠、面包屑路径查看，以及快速跳转上一个或下一个知识点。
- **知识点内容阅读**：支持展示数学公式、知识关系图和流程图，可在图文预览、知识点概览、原始 Markdown 文本等视图之间切换。
- **多栏学习界面**：支持灵活调整左侧目录、中间内容区等面板的大小或隐藏状态，方便专注阅读。
- **知识点维护**：支持在学习页面新增下级知识点、编辑知识点标题与属性、删除不需要的知识点（按用户权限开放）。
![知识点目录导航](files/study_treeview.png)


- **AI 学习助手**：在学习过程中可随时唤起 AI 助手，围绕当前知识点进行提问和多轮追问，查看推荐问题，对不满意的回答重新生成，并对回答进行有帮助或无帮助的评价。
![AI 学习助手](files/ai_assistant2.png)



### 3.3 智能学习模块

智能学习模块根据学生的学习历史和掌握情况推荐接下来要学习的内容，提供三种主要学习模式。

- **薄弱点优先学习**：优先挑选掌握程度较差或长时间未复习的知识点，引导学生集中攻克薄弱环节。
- **按重要性学习**：结合知识点的 A、B、C 重要性分类（A 类必须掌握、B 类重要、C 类补充）与学生当前掌握情况安排学习顺序，确保重点内容优先掌握。
- **随机学习**：从知识点范围内随机抽取内容进行学习和复习，打破固定顺序，适合日常自测和抽查。
- **动态推荐调整**：综合学习时长、学习频率、最近学习时间和掌握程度变化动态计算优先级，避免短时间内重复推荐刚学过的内容。
- **学习模式统计**：提供各学习模式的使用与推荐情况概览，帮助学生了解当前学习分布。
![智能学习](files/ai_study.png)



### 3.4 学习反馈模块

学习反馈模块用于记录学生每次学习后的真实收获，形成可追溯的个人学习轨迹。

- **提交学习反馈**：学习完一个知识点后，可填写本次学习时长（分钟）、掌握程度自评（A～E 五档）以及文字备注，系统自动关联当前学生和当前知识点。
- **个人反馈历史查询**：查看自己提交过的全部学习反馈记录，按条件筛选和回顾。
- **知识点反馈历史查询**：查看某一个具体知识点下自己提交过的历次反馈，直观对比该知识点掌握程度的变化过程。
- **支撑后续分析与推荐**：所有学习反馈作为后续智能推荐顺序和学习统计分析的统一数据来源。

### 3.5 统计分析模块

统计分析模块为学生和教师提供学习数据的图表化统计与分析，帮助定位薄弱环节、评估学习效果。

- **个人学习概览**：汇总学生的学习总时长、学习频次和整体掌握概况。
- **掌握情况分析**：统计各掌握程度等级的占比分布，筛选出掌握不佳的薄弱知识点清单。
- **学习趋势与进度跟踪**：展示一段时间内的学习变化趋势，跟踪已学知识点数量和整体学习进度，并可按教材汇总查看。
- **班级统计分析（教师）**：查看班级整体学习概览、各知识点的掌握热度对比、学生之间的学习情况横向对比，以及学生个体学习明细。
- **条件筛选与数据导出**：支持按教材、时间范围等条件筛选统计结果；教师可将学习记录导出为 Excel 或 CSV 表格文件，便于线下汇总和存档。

## 四、系统架构

### 4.1 系统架构

系统采用经典的 **前后端分离三层架构**：

```mermaid
flowchart TB
    subgraph CLIENT["客户端 React SPA (Vite)"]
        direction TB
        PAGES["页面层<br/>Login / Register / Dashboard / Study / Analysis"]
        STORE["状态层 Zustand (authStore)<br/>组件层 Navbar 等"]
        HTTP["网络层 axios → /api/**"]
        PAGES --> STORE --> HTTP
    end

    subgraph SERVER["服务端 Express 旧版子工程 (端口 3001)"]
        direction TB
        MW["中间件：CORS / express.json / JWT 认证"]
        ROUTES["路由层<br/>/api/auth · /api/textbooks · /api/knowledge-points<br/>/api/feedback · /api/analysis"]
        STATIC["静态资源 /uploads/**<br/>（教材 xlsx/md 文件）"]
        MW --> ROUTES --> STATIC
    end

    subgraph DATA["数据与文件存储"]
        direction LR
        DB[("PostgreSQL<br/>users / textbooks<br/>knowledge_points / study_feedbacks")]
        FILES[/"uploads/ 本地文件目录<br/>xlsx：知识点框架<br/>md：知识点详情（mermaid / LaTeX）"/]
    end

    CLIENT -- "HTTP + JWT (Bearer)" --> SERVER
    SERVER -- "Prisma ORM" --> DB
    SERVER -- "Multer 文件上传" --> FILES
```

**核心数据流：**
1. **导入**：管理员/用户在 Dashboard 上传一对文件（xlsx + md）→ 服务端解析 Excel 生成知识点树入库。
2. **学习**：Study 页左侧加载知识点树 → 点击节点 → 请求知识点详情 → 右侧进行知识点渲染 → 学生填写学习反馈（时长 + 掌握度 A~E + 备注）。
3. **分析**：Analysis 页聚合当前用户的反馈数据，输出学习时长、掌握度分布、薄弱知识点（C/D/E）列表与随机知识点。

### 4.2 目录结构

```
math-learning-system/
├── package.json              # 根工程，npm workspaces + concurrently 统一脚本
├── client/                   # 前端（React + TypeScript + Vite）
│   ├── index.html
│   ├── vite.config.ts
│   ├── package.json
│   └── src/
│       ├── main.tsx          # 应用入口
│       ├── App.tsx           # 路由定义与登录态守卫
│       ├── pages/            # Login / Register / Dashboard / Study / Analysis
│       ├── components/       # Navbar 等通用组件
│       ├── store/            # Zustand 状态（authStore）
│       ├── types/            # TypeScript 类型定义
│       └── utils/            # api.ts axios 封装
└── server/                   # 后端（Express + TypeScript）
    ├── package.json
    ├── prisma/
    │   ├── schema.prisma     # 数据模型定义
    │   └── migrations/       # 数据库迁移记录
    ├── uploads/              # 上传的教材文件（xlsx / md）
    └── src/
        ├── index.ts          # 服务入口，路由挂载
        ├── routes/           # auth / textbook / knowledgePoint / feedback / analysis
        ├── middleware/       # auth.ts JWT 认证中间件
        └── utils/            # prisma.ts 客户端单例
```

### 4.3 技术栈

**前端**

| 技术 | 版本 | 用途 |
| --- | --- | --- |
| React | ^18.2 | UI 框架 |
| TypeScript | ^5.3 | 类型安全 |
| Vite | ^5.0 | 构建与开发服务器 |
| React Router | ^6.20 | 前端路由 |
| Ant Design | ^5.12 | UI 组件库 |
| Zustand | ^4.4 | 轻量状态管理 |
| Axios | ^1.6 | HTTP 请求 |
| Mermaid | ^10.6 | 知识点关联图渲染 |

**后端**

| 技术 | 版本 | 用途 |
| --- | --- | --- |
| Node.js + Express | ^4.18 | Web 框架 / REST API |
| TypeScript | ^5.3 | 类型安全，tsx watch 热重载 |
| Prisma | ^5.7 | ORM 与数据库迁移 |
| PostgreSQL | — | 关系型数据库 |
| jsonwebtoken + bcryptjs | ^9 / ^2 | JWT 认证与密码加密 |
| Multer | ^1.4 | 多文件上传 |
| xlsx | ^0.18 | 解析知识点框架 Excel |
| marked | ^11.1 | Markdown 渲染 |
| CORS / dotenv / uuid | — | 跨域 / 环境变量 / 文件命名 |

### 4.4 数据结构

数据库共 4 张表（`server/prisma/schema.prisma`）：

```mermaid
erDiagram
    users ||--o{ study_feedbacks : "1:N 反馈"
    textbooks ||--o{ knowledge_points : "1:N 知识点(级联删除)"
    knowledge_points ||--o{ study_feedbacks : "1:N 反馈(级联删除)"

    users {
        int id PK "自增"
        string username "唯一"
        string email "唯一"
        string password "bcrypt 加密"
        datetime createdAt "创建时间"
        datetime updatedAt "更新时间"
    }

    textbooks {
        int id PK "自增"
        string title "标题"
        string subject "学科"
        string course "课程"
        string xlsxPath "知识点框架文件路径"
        string mdPath "知识点详情文件路径"
        datetime createdAt "创建时间"
        datetime updatedAt "更新时间"
    }

    knowledge_points {
        int id PK "自增"
        int textbookId FK "所属教材"
        string sectionId "章节编号"
        string level1 "一级知识点"
        string level2 "二级知识点(可空)"
        string level3 "三级知识点(可空)"
        string definition "定义(可空)"
        string properties "特性(可空)"
        int orderIndex "树内排序序号"
    }

    study_feedbacks {
        int id PK "自增"
        int userId FK "学生"
        int knowledgePointId FK "知识点"
        datetime studyDate "学习日期(默认当前时间)"
        int studyDuration "学习时长"
        string masteryLevel "掌握程度 A/B/C/D/E"
        string notes "备注(可空)"
        datetime createdAt "创建时间"
    }
```

关键约束与说明：

- `knowledge_points` 存在唯一约束 `@@unique([textbookId, sectionId])`，保证同一教材下章节编号唯一；
- `level1` 必填，`level2` / `level3` 可空，用于承载树状层级；`orderIndex` 控制同层排序；
- 知识点详情正文不存数据库，以 Markdown 文件存于 `uploads/`，通过 Mermaid 图 + LaTeX 公式呈现；
- `users`、`textbooks` 与 `knowledge_points`、`study_feedbacks` 之间均为级联删除（`onDelete: Cascade`）。

## 五、运行和维护

### 5.1 启动指令

当前主工程在仓库根目录运行（前端与后端开两个终端分别启动）：

```bash
# 终端 1：启动后端（NestJS watch 热重载，端口 3073）
pnpm dev:server

# 终端 2：启动前端（Vite 开发服务器，端口 5173）
pnpm dev
```

- 后端地址：`http://localhost:3073`，Swagger 接口文档：`http://localhost:3073/api`；端口由 `server/.env` 的 `PORT` 配置。
- 前端地址：`http://localhost:5173`；后端请求地址由 `web/.env` 的 `VITE_API_BASE_URL` 配置（修改后需重启前端）。
- 注意：根目录的 `pnpm dev`（或 `npm run dev`）**只启动前端**，不会启动后端。
- 首次启动（或刚同步新代码、数据库结构变更）后，先执行一次初始化：
  ```bash
  pnpm install
  pnpm --filter server exec prisma migrate deploy
  pnpm --filter server exec prisma generate
  ```
- 旧版 `math-learning-system/` 子工程如需启动：进入该目录执行 `npm run dev`（同时启动 Express 后端 3001 和 `client` 前端 5173）。

### 5.2 维护工具

以下命令均在仓库根目录执行：

```bash
# 数据库维护
pnpm --filter server exec prisma studio          # Prisma Studio：浏览器可视化查看/编辑数据
pnpm --filter server exec prisma migrate status  # 检查数据库迁移是否与代码一致
pnpm --filter server exec prisma migrate dev     # 修改 schema.prisma 后创建并应用新迁移
pnpm --filter server exec prisma generate        # 重新生成 Prisma Client

# 依赖与代码质量维护
pnpm install       # 安装/补齐依赖软链接（遇到找不到 xlsx 等包时使用）
pnpm typecheck     # TypeScript 类型检查（前后端）
pnpm lint          # ESLint 代码规范检查
pnpm test          # 单元测试（前端 Vitest / 后端 Jest）
```

维护注意事项：
- 修改 `schema.prisma` 后需依次执行 `migrate dev`（或 `migrate deploy`）和 `prisma generate`，并重启后端。
- Windows 下执行 `prisma generate` 若提示 `.dll` 文件被占用（`EPERM`），先停止正在运行的后端进程再执行。
- 修改 `server/.env`（端口、密钥等）或新增后端模块后需重启后端使配置生效。

## 六、下一步工作
- 智能学习模块完善，增加推荐出题能力
- 教材管理灵活，支持联动修改知识点框架和详情
- 增加对知识点的总结能力
