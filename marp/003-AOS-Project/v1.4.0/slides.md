---
marp: true
theme: default
paginate: true
html: true
size: 16:9
iksm-source: iksm/03-AOS-Project/AOS_intro.md
version: v1.4.0
---

<style>
/* ============ 全局基础 ============ */
section {
  background: #0b1020;
  color: #e8ecf8;
  font-family: "Microsoft YaHei", "PingFang SC", "Segoe UI", sans-serif;
  font-size: 20px;
  text-align: left;
  padding: 0;
}
section::after { color: #5a6490; }

/* ============ 统一标题（左上角） ============ */
.title {
  position: absolute; top: 34px; left: 64px; right: 64px;
  font-size: 30px; font-weight: 800; letter-spacing: 1px; color: #ffffff;
  line-height: 1.2;
}
.title::before {
  content: ""; position: absolute; left: -22px; top: 6px; bottom: 4px; width: 6px;
  border-radius: 3px; background: linear-gradient(180deg, #00e5ff, #7c4dff);
  box-shadow: 0 0 12px rgba(0, 229, 255, .7);
}
.title .no { color: #00e5ff; margin-right: 10px; }

/* ============ 题眼（标题下 2~3 行概括） ============ */
.gist {
  position: absolute; top: 88px; left: 64px; right: 64px;
  font-size: 16px; line-height: 1.55; color: #8b96b8;
}
.gist em { font-style: normal; font-weight: 700; color: #00e5ff; }
.gist em.p { color: #c792ff; } .gist em.g { color: #69f0ae; }
.gist em.o { color: #ffb020; } .gist em.r { color: #ff5470; }

/* ============ 内容区 / 补充信息 ============ */
.content { margin: 156px 64px 78px; height: 486px; }
.note {
  position: absolute; bottom: 22px; left: 64px; right: 64px;
  font-size: 13px; color: #6b7594; line-height: 1.5;
  border-top: 1px solid rgba(255,255,255,.09); padding-top: 10px;
}
.note b { color: #9fb4ff; font-weight: 600; }

/* ============ 动画 ============ */
@keyframes fadeUp { from { opacity: 0; transform: translateY(22px); } to { opacity: 1; transform: none; } }
@keyframes bgmove { 0%,100% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } }
@keyframes glow { 0%,100% { box-shadow: 0 0 30px rgba(0,229,255,.25); } 50% { box-shadow: 0 0 60px rgba(124,77,255,.4); } }
.content > * { animation: fadeUp .55s ease both; }
.content > *:nth-child(2) { animation-delay: .1s; }
.content > *:nth-child(3) { animation-delay: .2s; }
.content > *:nth-child(4) { animation-delay: .3s; }
.content > *:nth-child(5) { animation-delay: .4s; }
.content > *:nth-child(6) { animation-delay: .5s; }

/* ============ 卡片 ============ */
.card {
  background: rgba(255,255,255,.045); border: 1px solid rgba(255,255,255,.1);
  border-radius: 14px; padding: 16px 18px;
  transition: transform .25s ease, box-shadow .25s ease, border-color .25s ease;
}
.card:hover { transform: translateY(-4px); border-color: rgba(0,229,255,.45); box-shadow: 0 10px 32px rgba(0,229,255,.14); }
.card h4 { margin: 0 0 8px; font-size: 19px; font-weight: 700; color: #00e5ff; }
.card p { margin: 4px 0; font-size: 15px; line-height: 1.55; color: #c4cdea; }
.card.p h4 { color: #c792ff; } .card.g h4 { color: #69f0ae; }
.card.o h4 { color: #ffb020; } .card.r h4 { color: #ff5470; }
.card.slim { padding: 12px 14px; }
.card.slim h4 { margin: 0 0 4px; font-size: 16px; }
.card.slim p { margin: 0; font-size: 13px; line-height: 1.45; }

/* ============ 左右结构 6 : 3.5 ============ */
.cols { display: flex; gap: 26px; height: 100%; }
.col-l { flex: 6; min-width: 0; }
.col-r { flex: 3.5; min-width: 0; }

/* ============ 等分列表结构 ============ */
.grid { display: flex; gap: 16px; height: 100%; }
.grid > * { flex: 1 1 0; min-width: 0; }
.grid.wrap { flex-wrap: wrap; align-content: stretch; }
.grid.wrap > * { flex: 1 1 30%; }
.vlist { display: flex; flex-direction: column; gap: 14px; height: 100%; }

/* ============ 标签 / 步骤 ============ */
.chips { display: flex; flex-wrap: wrap; gap: 8px; }
.chip {
  padding: 5px 13px; border-radius: 999px; font-size: 14px; font-weight: 600;
  background: rgba(0,229,255,.1); border: 1px solid rgba(0,229,255,.35); color: #7fe9ff;
}
.chip.p { background: rgba(199,146,255,.1); border-color: rgba(199,146,255,.4); color: #d8b6ff; }
.chip.g { background: rgba(105,240,174,.1); border-color: rgba(105,240,174,.4); color: #9ff5c8; }
.chip.o { background: rgba(255,176,32,.1); border-color: rgba(255,176,32,.4); color: #ffd07a; }
.chip.r { background: rgba(255,84,112,.1); border-color: rgba(255,84,112,.4); color: #ff9db1; }

ul.tight { margin: 6px 0 0; padding-left: 20px; }
ul.tight li { font-size: 15px; line-height: 1.7; color: #c4cdea; }
ul.tight li b { color: #7fe9ff; }

/* ============ 封面 ============ */
section.cover {
  background: linear-gradient(120deg, #070b18, #101a3d, #1a0f38, #070b18);
  background-size: 300% 300%; animation: bgmove 10s ease infinite;
}
section.cover .grid-bg {
  position: absolute; inset: 0;
  background-image: linear-gradient(rgba(127,233,255,.05) 1px, transparent 1px), linear-gradient(90deg, rgba(127,233,255,.05) 1px, transparent 1px);
  background-size: 52px 52px;
  -webkit-mask-image: radial-gradient(circle at 50% 42%, #000 25%, transparent 78%);
  mask-image: radial-gradient(circle at 50% 42%, #000 25%, transparent 78%);
}
section.cover .orb { position: absolute; border-radius: 50%; filter: blur(75px); opacity: .55; }
section.cover .orb1 { width: 400px; height: 400px; background: #00b8d4; top: -110px; right: 30px; animation: glow 5s ease infinite; }
section.cover .orb2 { width: 330px; height: 330px; background: #7c4dff; bottom: -90px; left: 50px; animation: glow 6s ease infinite; }
section.cover .orb3 { width: 210px; height: 210px; background: #ff4d8d; top: 42%; left: -70px; opacity: .3; animation: glow 7s ease infinite; }
section.cover .num { position: absolute; right: 24px; bottom: -78px; font-size: 340px; font-weight: 900; line-height: 1; color: rgba(255,255,255,.045); }
section.cover .brand { position: absolute; top: 44px; left: 64px; font-size: 16px; letter-spacing: 5px; color: #7fe9ff; font-weight: 700; display: flex; align-items: center; gap: 10px; }
section.cover .brand .dot { width: 10px; height: 10px; border-radius: 2px; background: linear-gradient(135deg, #00e5ff, #7c4dff); box-shadow: 0 0 12px rgba(0,229,255,.8); }
section.cover .ver { position: absolute; top: 38px; right: 64px; font-size: 13px; letter-spacing: 2px; color: #7fe9ff; border: 1px solid rgba(0,229,255,.4); border-radius: 999px; padding: 5px 16px; background: rgba(0,229,255,.08); }
section.cover h1 {
  position: absolute; top: 176px; left: 0; right: 0; text-align: center;
  font-size: 132px; font-weight: 900; letter-spacing: 32px; margin: 0; color: transparent;
  background: linear-gradient(92deg, #ffffff 18%, #7fe9ff 55%, #c792ff 92%);
  -webkit-background-clip: text; background-clip: text;
  filter: drop-shadow(0 0 30px rgba(0,229,255,.35));
}
section.cover .en { position: absolute; top: 360px; left: 0; right: 0; text-align: center; font-size: 15px; letter-spacing: 8px; color: #6b7ba6; font-weight: 600; }
section.cover .line { position: absolute; top: 408px; left: 50%; transform: translateX(-50%); width: 170px; height: 3px; border-radius: 2px; background: linear-gradient(90deg, transparent, #00e5ff, #7c4dff, transparent); box-shadow: 0 0 16px rgba(0,229,255,.65); }
section.cover .sub { position: absolute; top: 436px; left: 0; right: 0; text-align: center; font-size: 22px; color: #aebadd; letter-spacing: 4px; }
section.cover .meta { position: absolute; bottom: 42px; left: 64px; right: 64px; display: flex; justify-content: space-between; font-size: 13px; color: #64719b; letter-spacing: 2px; border-top: 1px solid rgba(255,255,255,.1); padding-top: 16px; }

/* ============ 架构条 ============ */
.stack { display: flex; flex-direction: column; gap: 8px; height: 100%; }
.stack .card { padding: 10px 14px; }
.stack .card h4 { margin: 0 0 2px; font-size: 16px; }
.stack .card p { margin: 0; font-size: 13px; line-height: 1.4; }

/* 配图 / 关系图重点页：图占内容区绝大部分 */
section.shot .gist { top: 74px; font-size: 15px; }
section.shot .content {
  margin: 108px 36px 22px;
  height: 582px;
  display: flex;
  align-items: center;
  justify-content: center;
}
section.shot .content img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}
section.shot .content img.ui {
  border-radius: 10px;
  border: 1px solid rgba(127,233,255,.28);
  box-shadow: 0 18px 48px rgba(0,0,0,.45);
}

pre.cmd {
  margin: 8px 0 0;
  padding: 8px 10px;
  border-radius: 8px;
  background: rgba(0,0,0,.35);
  border: 1px solid rgba(255,255,255,.08);
  color: #d5def5;
  font-size: 12.5px;
  line-height: 1.45;
  white-space: pre-wrap;
  font-family: "WenQuanYi Micro Hei Mono", "Microsoft YaHei", Consolas, monospace;
}
.url {
  margin: 3px 0;
  font-size: 12.5px;
  line-height: 1.4;
  color: #d7e4ff;
  word-break: break-all;
  font-family: Consolas, "WenQuanYi Micro Hei Mono", monospace;
}
</style>

<!-- _class: cover -->
<!-- _paginate: false -->

<div class="grid-bg"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>
<div class="num">03</div>
<div class="brand"><span class="dot"></span>IKSM · 知识转化</div>
<div class="ver">v1.4.0</div>

<h1>AOS</h1>
<div class="en">AGENT&nbsp;&nbsp;OPERATION&nbsp;&nbsp;SYSTEM</div>
<div class="line"></div>
<div class="sub">企业多租户的智能体运营平台</div>
<div class="meta"><span>iksm / 03-AOS-Project</span><span>依据 AOS · mydoc/AOS_intro.md</span><span>Marp → HTML Slide</span></div>

---

<div class="title"><span class="no">00</span>这是什么</div>
<div class="gist">AOS 用 <em>Qwen Code CLI 0.26.4</em> 做执行底座，做的是企业多租户的智能体运营平台。缺的不是「模型不可用」，是一套把模型、工具、数据、权限和审计收在一起的<em class="g">运行底座</em>。</div>

<div class="content">
<div class="grid">
  <div class="card r">
    <h4>接入碎片化</h4>
    <p>各团队直连上游模型。</p>
    <p>密钥散落，限流和计费统一不了。</p>
  </div>
  <div class="card o">
    <h4>执行不可控</h4>
    <p>智能体跑在开发机或宿主进程里。</p>
    <p>文件、网络、Shell 没有边界，高风险操作缺少人工确认。</p>
  </div>
  <div class="card">
    <h4>过程不可见</h4>
    <p>一轮对话里的模型调用、工具调用、失败和用量没有结构化记录。</p>
  </div>
  <div class="card p">
    <h4>交付不可迁移</h4>
    <p>定义和运行环境耦在一起。</p>
    <p>换环境无法复现，也离不开 Web。</p>
  </div>
</div>
</div>

<div class="note"><b>只讲 mydoc/AOS_intro.md。</b>四个缺口都写在 §1.1。后面的模块是把这四件事收口，不另加能力。</div>

---

<div class="title"><span class="no">00</span>内容地图</div>
<div class="gist">顺序跟上游：<em>立场、双入口和首版边界</em>，<em class="g">四个模块</em>，<em class="p">沙箱、引擎和一次运行</em>，然后是目录、技术栈、<em class="o">运行与维护</em>、数据和<em class="r">安全红线</em>。</div>

<div class="content">
<div class="vlist">
  <div class="grid" style="height:auto;">
    <div class="card"><h4>01 背景与边界</h4><p>四条立场。控制台内访问和独立无壳是第四条。RAG 知识库已包含；其余暂不交付项仍标成未实现。</p></div>
    <div class="card g"><h4>02 四个模块</h4><p>定义中心增加 RAG 知识库。运行中心可换模型／底座，也能嵌入，也能换风格。</p></div>
    <div class="card p"><h4>03 架构与引擎</h4><p>分层图加入 RAG Worker。进程角色含 rag_worker。Docker 沙箱和可插拔底座仍在。</p></div>
  </div>
  <div class="grid" style="height:auto;">
    <div class="card"><h4>04–05 目录与技术栈</h4><p>命令都在 app/ 下。目录补上 rag_*.py 与 rag_worker.py。版本按上游锁定。</p></div>
    <div class="card o"><h4>06 运行与维护</h4><p>统一本地启动是公共配置、API、独立 RAG Worker、再选前端。前端可以走 Vite，也可以走后端静态预览。先固定 AOS_CREDENTIAL_KEK。</p></div>
    <div class="card r"><h4>07–08 数据与红线</h4><p>24 张表和生成参数仍在。编排、长期记忆、Workflow 等仍未实现。RAG 已从该清单拿掉。</p></div>
  </div>
</div>
</div>

<div class="note"><b>溯源：</b>iksm/03-AOS-Project/AOS_intro.md ← zhenggsh/AOS mydoc/AOS_intro.md，commit 393aa7c60498c47d4d1a7876638d881363bd3df5（startup combine，2026-12-29 22:35 Asia/Shanghai）。</div>

---

<div class="title"><span class="no">01</span>四条设计立场</div>
<div class="gist">执行底座仍是 <em>Qwen Code CLI 0.26.4</em>。前三条不变，第四条是<em class="g">运行工作台双入口</em>。第三条的句末按原文保留。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>1 · 设计与运行分离</h4>
    <p>设计模块做智能体能力开发的集成，只能做有限测试。</p>
    <p>运行模块负责管控、沙箱、审批、记忆和迭代。</p>
    <p>企业长期记忆未实现、不在 MVP。</p>
  </div>
  <div class="card g">
    <h4>2 · 独立的后台运行</h4>
    <p>后台智能体不依赖于 Web。</p>
    <p>为的是移植、后台能力定制与封装，以及企业级运行管理。</p>
  </div>
  <div class="card p">
    <h4>3 · 独立的监控运营</h4>
    <p>上游原文是「使用同一的后台」看运行状态、资源用量和异常事件，界面和接口是统一的。</p>
    <p>句末原话是「支持计费数据支持！！。」，不扩写成计费系统。</p>
  </div>
  <div class="card o">
    <h4>4 · 运行工作台双入口</h4>
    <p>同一套工作台，可以在完整三中心里打开，也可以用绝对 URL 嵌入或单独打开。</p>
    <p>下一页是两种地址。</p>
  </div>
</div>
</div>

<div class="note"><b>「记忆」只是立场用词。</b>§1.4 写明企业长期记忆不交付。「支持计费数据支持！！。」只按源文收录。禁止 latest、preview、nightly。</div>

---

<div class="title"><span class="no">01</span>运行工作台双入口</div>
<div class="gist">方式一<em>带壳</em>，留着三中心导航和风格切换。方式二<em class="g">无壳</em>，全视口只有工作台。两边共用同一工作台和 <em>/api/v1</em>。</div>

<div class="content">
<div class="vlist">
  <div class="card slim">
    <h4>方式一 · 控制台内访问（带壳）</h4>
    <p>经运行中心顶栏／侧栏进入，保留三中心导航与系统风格切换。</p>
    <p class="url">http://127.0.0.1:3000/run/agents/&lt;agentId&gt;</p>
    <p class="url">http://127.0.0.1:3000/run/agents/b027ed98-1a8c-4f12-bd16-aa659ea00c21</p>
  </div>
  <div class="card slim">
    <h4>方式二 · 独立无壳访问（嵌入／单独打开）</h4>
    <p>不渲染顶栏与中心侧栏。复用同源会话 Cookie，未登录先登录再回跳原 URL。无跨中心主导航。可选 conversationId 深链到指定任务。</p>
    <p class="url">http://127.0.0.1:3000/run/embed/agents/&lt;agentId&gt;</p>
    <p class="url">http://127.0.0.1:3000/run/embed/agents/&lt;agentId&gt;?conversationId=&lt;conversationId&gt;</p>
    <p class="url">http://127.0.0.1:3000/run/embed/agents/b027ed98-1a8c-4f12-bd16-aa659ea00c21?conversationId=84306687-6aa9-4855-81b0-f28ed01041c5</p>
  </div>
</div>
</div>

<div class="note"><b>独立页本阶段不做跨站匿名令牌</b>，需同站或先完成登录。本地开发用 http://127.0.0.1:3000，Vite 绑定的是 IPv4。</div>

---

<div class="title"><span class="no">01</span>建设目标</div>
<div class="gist">六项目标按上游现行原文。多模式编排里写了 <em class="r">Plan-Execute</em>，该项不交付。顺序、并行、条件、循环、ReAct 只记为目标。</div>

<div class="content">
<div class="grid wrap">
  <div class="card slim"><h4>统一模型接入</h4><p>租户管理员在 Web 配多个 OpenAI 兼容端点、模型和凭证，再授权给智能体。</p></div>
  <div class="card slim g"><h4>工作区隔离</h4><p>每个智能体一份独立、持久、可版本化的运行目录。租户之间不可互访。</p></div>
  <div class="card slim r"><h4>多模式编排</h4><p>目标列出顺序、并行、条件、循环、ReAct、Plan-Execute。Plan-Execute 未实现。其余不记成已交付。</p></div>
  <div class="card slim"><h4>工具集成</h4><p>目标包括公开 API、MCP 接口和业务自定义接口。定义中心写了 REST 与 MCP 的注册。</p></div>
  <div class="card slim p"><h4>能力开放</h4><p>智能能力通过接口对外提供。上游没有再写单独的开放产品形态，这里不补。</p></div>
  <div class="card slim g"><h4>独立运行包</h4><p>每个 Agent 是完整目录加文件。不依赖 Web 进程就能交互执行。</p></div>
</div>
</div>

<div class="note"><b>目标不是上线清单。</b>§1.4 的暂不交付项全部标成未实现。RAG 知识库已包含，不写在这六项目标里。流式 Run 和显式 session_id 写在运行中心。</div>

---

<div class="title"><span class="no">01</span>首版边界</div>
<div class="gist">MVP 聚焦基础闭环。现已包含<em class="g">租户 RAG 知识库</em>。其余下面这些仍是<em class="r">暂不交付</em>。模型里留了扩展字段，也不等于功能已经可用。</div>

<div class="content">
<div class="vlist">
  <div class="card g">
    <h4>现已包含 · RAG 知识库</h4>
    <p>五类切分、向量索引、多库检索、Rerank、REST 工具与 Python Skill。</p>
  </div>
  <div class="grid wrap" style="height:auto;">
    <div class="card slim r"><h4>多 Agent 自动编排</h4><p>暂不交付</p></div>
    <div class="card slim r"><h4>Plan-Execute</h4><p>暂不交付</p></div>
    <div class="card slim r"><h4>Reflexive Agent</h4><p>暂不交付</p></div>
    <div class="card slim r"><h4>企业长期记忆</h4><p>暂不交付</p></div>
    <div class="card slim r"><h4>Workflow</h4><p>暂不交付</p></div>
    <div class="card slim r"><h4>跨 Runner 高可用</h4><p>暂不交付</p></div>
    <div class="card slim r"><h4>Responses API</h4><p>暂不交付</p></div>
    <div class="card slim o"><h4>Anthropic／Gemini 原生协议</h4><p>暂不交付。pattern、protocol 若不是 MVP 值，API 直接拒绝。</p></div>
  </div>
</div>
</div>

<div class="note"><b>不要把扩展字段讲成已上线。</b>SSO 的 oidc 字段同样只是预留。RAG 已写入 §1.4，不再列入不交付清单。</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">02</span>四模块怎么连</div>
<div class="gist">节点和连线与上游 <em>flowchart LR</em> 相同。实线是发布、加载、创建 Run、消费同一包、读取事实；虚线是三个 Web 中心<em class="g">共享 /api/v1</em>。</div>

<div class="content">
  <img src="assets/modules.png" alt="四模块关系：定义中心发布 Agent Package，运行中心经执行器消费同一包，独立后台加载该包，运维中心读取事件、用量和审计" />
</div>

---

<div class="title"><span class="no">02</span>四个模块，一套控制面</div>
<div class="gist">定义、运行、运维可以<em>单独构建、单独启动</em>。这是故障域分开，<em class="o">不是</em>三份数据或三套权限。独立后台连 Web 都不依赖。</div>

<div class="content">
<div class="grid">
  <div class="card"><h4>定义中心</h4><p>配环境、写 Agent、做开发测试，发布不可变的 Agent Package。</p><p>不跑正式 Run，不把生产凭证给草稿。</p></div>
  <div class="card g"><h4>运行中心</h4><p>给最终用户的专属工作台。带壳和无壳共用它，创建 Run，消费已经发布的包。</p><p>不展示默认完整开发报文，不扫未授权目录。嵌入页不做跨站匿名令牌。</p></div>
  <div class="card p"><h4>运维中心</h4><p>看运行事实：概览、证据、用量、审计。</p><p>只读。不改结果，不看密钥明文。</p></div>
  <div class="card o"><h4>独立运行后台</h4><p>目录加文件加本地入口。加载单个包，自己调 Qwen 和本地 Skill／工具。</p><p>不依赖三个 Web、平台库或消息队列。</p></div>
</div>
</div>

<div class="note"><b>共享的是：</b>版本化 API、统一 IAM、同一套对象模型。包在 ~/Agents/&lt;agent&gt;。</div>

---

<div class="title"><span class="no">02</span>定义中心</div>
<div class="gist">管「怎么连」和「是什么」。发布物是<em>不可变的 Agent Package</em>，可以激活，也可以回滚。凭证<em class="o">只以密文入库</em>。新增<em class="g">RAG 知识库</em>。测试可以选快速／完整。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="grid wrap" style="height:100%;">
      <div class="card slim"><h4>Provider／模型</h4><p>连接与鉴权，以及身份、能力、默认生成参数。两级归属。</p></div>
      <div class="card slim"><h4>工具注册</h4><p>REST、MCP（stdio／HTTP／SSE）。有版本、试运行和文件化留痕。</p></div>
      <div class="card slim g"><h4>Skill</h4><p>上传、校验、版本、绑定、原子同步、漂移检测。</p></div>
      <div class="card slim p"><h4>RAG 知识库</h4><p>多文件上传、五类切分、全库快照索引、停止索引、Embedding 配置重建、多库检索、工具与 Python Skill 封装。</p></div>
      <div class="card slim"><h4>Agent 定义</h4><p>草稿、配置版本、绑定模型／工具／Skill。生成参数是模型默认 ⊕ Agent 覆盖。</p></div>
      <div class="card slim"><h4>开发测试</h4><p>中心里直接开会话。快速压低工具／轮次预算，完整则保留。看结构化调用链。</p></div>
      <div class="card slim o"><h4>发布</h4><p>版本化成不可变包。支持激活与回滚。</p></div>
    </div>
  </div>
  <div class="col-r">
    <div class="card r" style="height:100%;">
      <h4>边界</h4>
      <p>不直接执行正式 Run。</p>
      <p>不向草稿暴露生产凭证。</p>
      <p>下一页是正文引用的测试画面。模型管理截图不单开一页。</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>模型管理截图</b>在知识目录 files/定义中心-模型.png，上游正文没有引用，本套胶片不单独开页。</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">02</span>定义中心 · 开发测试</div>
<div class="gist">定义中心里直接发起测试会话。可选<em>快速／完整</em>：压低或保留工具／轮次预算。看的是<em class="g">结构化调用链</em>。</div>

<div class="content">
  <img class="ui" src="assets/定义中心-测试.png" alt="定义中心测试画面，上游文件为定义中心-测试.png" />
</div>

---

<div class="title"><span class="no">02</span>运行中心</div>
<div class="gist">单 Agent 工作台：左功能与任务，中对话，右本地目录与工具。两侧栏可<em>完全隐藏</em>，问答区顶栏一键恢复。临时换的是本次 Run 的<em class="g">模型与底座</em>。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>Agent 中心</h4><p>只列当前租户有权访问、包状态为 READY 或 ACTIVE 的 Agent。</p></div>
    <div class="card slim g"><h4>对话运行</h4><p>每轮一个 Run。SSE 推文本和工具状态。可以取消，也可以显式重试。</p></div>
    <div class="card slim"><h4>会话恢复</h4><p>用显式 session_id 映射。不用「最近会话」代替。</p></div>
    <div class="card slim p"><h4>临时切换模型／底座</h4><p>本次可选 qwen_cli 或 direct_llm。写入本次 Run 快照，不改已发布 Package。</p></div>
  </div>
  <div class="col-r vlist">
    <div class="card slim"><h4>调用链</h4><p>执行中看过程摘要。已完成的回复双击 ASSISTANT 标题，可回看调用历史。</p></div>
    <div class="card o slim"><h4>审批</h4><p>高风险操作转人工。运行中心跳到审批中心，通过后再「继续执行」。</p></div>
    <div class="card slim"><h4>工作目录</h4><p>只读浏览。文本可以原位预览，也可以下载。</p></div>
    <div class="card r slim"><h4>边界</h4><p>不展示默认完整开发报文。不直接扫描未授权目录。嵌入页不做跨站匿名令牌。</p></div>
  </div>
</div>
</div>

<div class="note"><b>下一页是运行中心原图。</b>上游把 `运行中心-运行.png` 放在运维中心一节之后，alt 是「运维中心 运行工作区」。</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">02</span>运行中心 · 专属工作台</div>
<div class="gist">左侧功能与任务，中间对话，右侧本地目录与工具。两侧栏可以完全隐藏，问答区顶栏一键恢复。</div>

<div class="content">
  <img class="ui" src="assets/运行中心-运行.png" alt="运行中心工作台：左侧任务、中间对话、右侧本地目录" />
</div>

---

<div class="title"><span class="no">02</span>嵌入工作台与系统风格</div>
<div class="gist">无壳地址复用会话 Cookie。顶栏可以在<em class="p">蓝底 theme-azure</em>和<em>白底 theme-light</em>之间换，偏好写进 <em>localStorage</em>。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>嵌入工作台</h4>
      <p>无壳 URL 是 /run/embed/agents/{agentId}，可选 ?conversationId=。</p>
      <p>未登录先登录，再回跳原来的 URL。没有跨中心主导航。</p>
      <p class="url">https://&lt;host&gt;/run/embed/agents/&lt;agentId&gt;?conversationId=&lt;可选&gt;</p>
      <p>同源已登录，或先登录，才能打开。本阶段不做跨站匿名令牌。</p>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card slim p"><h4>theme-azure</h4><p>蓝底。从带壳页的顶栏切换。</p></div>
    <div class="card slim"><h4>theme-light</h4><p>白底。偏好写入 localStorage。</p></div>
    <div class="card slim o"><h4>和无壳页的关系</h4><p>方式一保留系统风格切换。方式二不渲染顶栏和中心侧栏。</p></div>
  </div>
</div>
</div>

<div class="note"><b>direct_llm 与 qwen_cli 的差别在架构页。</b>这里只记运行中心可以临时选，而且不回写已发布的包。</div>

---

<div class="title"><span class="no">02</span>运维中心</div>
<div class="gist">依据是运行事实，不是再操作一遍智能体。Mock 用量<em class="o">单独展示</em>。审计主体包括 user、runner、gateway、system。</div>

<div class="content">
<div class="grid">
  <div class="card"><h4>概览</h4><p>运行总量、成功率、活跃 Run、审批和用量。</p></div>
  <div class="card g"><h4>运行证据</h4><p>按 Run 下钻。看事件时间线、调用记录和关联文件证据。</p></div>
  <div class="card p"><h4>用量统计</h4><p>Web 调用次数、Token、状态、时延。Mock 用量分开。</p></div>
  <div class="card o"><h4>审计日志</h4><p>谁对什么资源做了授权，结果是什么。</p></div>
</div>
</div>

<div class="note"><b>只读边界：</b>不改变运行结果，不绕过文件访问权限，不可查看密钥明文。这一节上游没有单独的运维截图。</div>

---

<div class="title"><span class="no">02</span>独立 Agent 运行后台</div>
<div class="gist">一份目录就能跑。入口是 <em>bin/agent.sh</em> 和纯标准库的 <em class="g">bin/aos_agent.py</em>。命令行用来扩展能力，也用来做业务定制。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>形态</h4><p>目录加文件，加本地启动入口。不依赖三个 Web 中心、平台数据库或消息队列。</p></div>
    <div class="card slim g"><h4>可移植</h4><p>包里有定义、项目指令、非敏感配置、工具描述、协议适配器、Skill、测试和版本元数据。</p></div>
    <div class="card slim p"><h4>可扩展</h4><p>支持命令行接口，用来扩展能力、定制业务。</p></div>
  </div>
  <div class="col-r">
    <div class="card r" style="height:100%;">
      <h4>包里不带这些</h4>
      <ul class="tight">
        <li>明文密钥</li>
        <li>其他租户的数据</li>
        <li>模型权重</li>
        <li>宿主机沙箱策略</li>
      </ul>
    </div>
  </div>
</div>
</div>

<div class="note"><b>§6.2 的启动命令用的是 aos_agent.py。</b>agent.sh 仍写在这一节的形态里。Prompt 走 stdin 写在安全红线。</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">03</span>四层架构</div>
<div class="gist">自上而下仍是上游 <em>flowchart TB</em>：访问层、控制面 /api/v1、执行面、持久化。独立 CLI 画在访问层，<em class="o">图上没有从它连出的箭头</em>。</div>

<div class="content">
  <img src="assets/layers.png" alt="分层架构：访问层、控制面、执行面、持久化，以及上游原有连线" />
</div>

---

<div class="title"><span class="no">03</span>连线只到这些地方</div>
<div class="gist">Web 进 FastAPI，再分到定义、运行、运维。Run 交给执行器。执行器写文件事实源和库，并走到网关、审批和沙箱。沙箱下面才是 Mock。</div>

<div class="content">
<div class="grid">
  <div class="card slim">
    <h4>访问层</h4>
    <p>三中心 Web：Runtime / Definition / Ops。</p>
    <p>独立后台和 Qwen Code CLI 画在同一层，上游图没有给它出边。</p>
  </div>
  <div class="card slim p">
    <h4>控制面</h4>
    <p>认证、RBAC、CSRF、SSE。</p>
    <p>定义服务管 Provider、Model、Agent、Tool、Skill、Package。</p>
    <p>运行服务管会话、Run、Attempt、审批。运维服务管证据、用量、审计。</p>
  </div>
  <div class="card slim g">
    <h4>执行面</h4>
    <p>后台执行器 / Runner。</p>
    <p>Model Gateway 用短期令牌换上游凭证。</p>
    <p>审批代理在 Hook 里同步等决定。沙箱或 dev_host 引擎之下有独立 Mock LLM。</p>
    <p>RAG Worker 做全库索引与版本激活，连到库和文件。</p>
  </div>
  <div class="card slim o">
    <h4>持久化</h4>
    <p>PostgreSQL 16，预览可以用 SQLite。</p>
    <p>事件文件是事实源，旁边是 Agent 工作区。</p>
    <p>Redis 只在 Compose 里可选，不是事实源。</p>
  </div>
</div>
</div>

<div class="note"><b>库不是唯一记录。</b>定义服务、执行器和 RAG Worker 都写文件；API、执行器、网关、RAG Worker 写 PostgreSQL。</div>

---

<div class="title"><span class="no">03</span>进程角色与 RAG Worker</div>
<div class="gist">开发／预览可以把控制面和执行面放进同一个 FastAPI，用 <em>AOS_SERVICE_ROLE</em> 区分。新增 <em class="g">rag_worker</em>：常驻领取索引任务，不暴露 HTTP。当前实现选独立进程。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="grid wrap" style="height:100%;">
      <div class="card slim"><h4>api · 8000</h4><p>控制面 /api/v1。预览时内嵌 /mock。</p></div>
      <div class="card slim p"><h4>gateway · 18080</h4><p>短期令牌换真实上游凭证，并采集原始报文。</p></div>
      <div class="card slim o"><h4>approval · 18081</h4><p>在 Hook 内等待，返回明确的允许或拒绝。</p></div>
      <div class="card slim g"><h4>mock · 18082</h4><p>独立 Mock LLM，OpenAI 兼容。没有 Qwen 或 Docker 时用来验证。</p></div>
      <div class="card slim"><h4>rag_worker · 无端口</h4><p>RAG 全库索引常驻 Worker。持续领取数据库队列任务，不暴露 HTTP。</p></div>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card slim"><h4>启动一次即可</h4><p>系统启动时运行一次，持续轮询后续索引。任务状态在数据库。重启后可继续领取仍处于 QUEUED 的任务。</p></div>
    <div class="card slim o"><h4>协作停止</h4><p>RUNNING 任务支持协作停止。取消不会激活不完整索引。</p></div>
    <div class="card slim p"><h4>为何独立进程</h4><p>避免 --reload 或多实例启动产生重复 Worker，并隔离长时间 Embedding、崩溃恢复和数据库锁竞争。生产继续用独立 rag_worker。</p></div>
    <div class="card slim"><h4>独立后台接入</h4><p>direct_upstream 或 managed_gateway。这是本地模式，不是平台治理里的那一套。</p></div>
  </div>
</div>
</div>

<div class="note"><b>怎么把进程拉起来写在 §6。</b>若未来增加内嵌模式，必须同时处理多实例互斥、优雅停止和任务对账。</div>

---

<div class="title"><span class="no">03</span>为什么把执行关进 Docker</div>
<div class="gist">改文件、跑命令、访问网络，都算<em class="r">不可信执行</em>。生产路径用 Docker 把整段 Qwen CLI 关进沙箱，而不是让模型进程直接长在宿主机上。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>whole-CLI 沙箱</h4><p>Runner 用宿主机 Docker socket 启动。镜像 ghcr.io/qwenlm/qwen-code:0.26.4，以 sha256 digest 锁定。容器里不再跑 Docker daemon。</p></div>
    <div class="card slim g"><h4>边界与密钥</h4><p>沙箱提供文件系统和网络边界，工作区按租户／Agent 挂载。上游密钥不进沙箱，只经 Model Gateway 用短期令牌换入。</p></div>
    <div class="card slim"><h4>同一锁定环境</h4><p>System Hook（PreToolUse 失败关闭）和资格探针在这套环境里生效，版本与行为可复现。</p></div>
  </div>
  <div class="col-r vlist">
    <div class="card slim r"><h4>无隔离</h4><p>工具／Shell 权限接近 Runner 进程账号，误触或越权可直接影响宿主机。</p></div>
    <div class="card slim o"><h4>多租户难兜住</h4><p>只靠目录约定。进程一旦越界，难以防跨租户读写。</p></div>
    <div class="card slim r"><h4>易旁路，也难验收</h4><p>关闭沙箱、yolo、无 Hook 的宿主进程都会破坏失败关闭。各机 Node／Qwen／依赖不一致。规范不承认无沙箱路径为验收通过。</p></div>
  </div>
</div>
</div>

<div class="note"><b>右栏是「不用 Docker、宿主直跑」的问题。</b>本地可以没有 Docker。生产验收路径仍须 Docker 沙箱加 qwen_cli。</div>

---

<div class="title"><span class="no">03</span>两个执行底座</div>
<div class="gist">用户或 Package 选编排实现。定义中心测试页有下拉，也可以 <em>GET /api/v1/execution-backends</em>。选中的值写进本次 Run，<em class="o">不改已发布 Package</em>。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>qwen_cli · 默认</h4>
    <p>经 Qwen Headless 做 Agent 循环：工具、工作区、Hook。</p>
    <p>再按环境落到后面的引擎。未指定时也走这条。</p>
  </div>
  <div class="card p">
    <h4>direct_llm</h4>
    <p>平台签发短期令牌后，经 Gateway 单次透传 chat/completions。</p>
    <p>无工具、无 Qwen、无沙箱。这是一条可用的透传，不是未实现的功能。</p>
  </div>
</div>
</div>

<div class="note"><b>界面上的区分是：</b>MOCK、DEV-HOST、沙箱、direct_llm。下一页是引擎表。上游这一节的标题写的是「三条引擎」。</div>

---

<div class="title"><span class="no">03</span>引擎：标题写三条，表里还有 direct_llm</div>
<div class="gist">底座是 qwen_cli 或未指定时，再按环境选引擎。表里四行都按上游收录。<em class="r">生产／验收只有沙箱加 qwen_cli</em>。dev_host 能联调，生产严禁。</div>

<div class="content">
<div class="grid wrap">
  <div class="card slim"><h4>mock_embedded</h4><p>默认预览：没开 dev_host，也没设 AOS_QWEN_REQUIRED。不需要 Docker。内嵌剧本，不调上游。用来在没有 Qwen、没有 Docker 时验控制面。</p></div>
  <div class="card slim o"><h4>dev_host</h4><p>AOS_ENV=development，且显式 AOS_DEV_HOST_EXECUTION=true，模型不是 Mock。不需要 Docker。宿主直跑 Qwen 联调真实上游。Hook 仍强制。非验收，生产严禁。</p></div>
  <div class="card slim g"><h4>qwen_headless · 沙箱</h4><p>生产：AOS_QWEN_REQUIRED=true，探针通过。需要 Docker。唯一生产／验收执行路径。</p></div>
  <div class="card slim p"><h4>direct_llm</h4><p>快照里 execution_backend=direct_llm。不需要 Docker。文本透传，并诚实标记无沙箱。这一行写在同一张引擎表里。</p></div>
</div>
</div>

<div class="note"><b>不得冒充。</b>本地可以走 Mock、dev_host 或 direct_llm。不得以关闭沙箱或宿主进程冒充生产执行。</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">03</span>一次运行的完整链路</div>
<div class="gist">参与者按更新后的 <em>sequenceDiagram</em>：浏览器、控制面、执行器、Model Gateway、Qwen Headless、上游模型、审批 Hook。工具调用是<em class="o">可选</em>的。</div>

<div class="content">
  <img src="assets/run-sequence.png" alt="一次运行：创建 Run、领取、探针与短期令牌、Headless 多轮、网关转发上游、可选审批、SSE、终态" />
</div>

---

<div class="title"><span class="no">03</span>从浏览器到终态的九步</div>
<div class="gist">直连聊天产品通常只有「前端 → 模型」。这里会穿过代理、控制面、执行器、Headless、网关和上游。一轮提问常常对应<em class="p">多次</em>上游调用。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>1 · 浏览器</h4><p>定义中心测试或运行中心会话提交 Prompt，轮询状态与调用链，SSE 订阅事件。</p></div>
    <div class="card slim"><h4>2 · Vite :3000</h4><p>/api 转到控制面 :8000。生产由 nginx 反代。</p></div>
    <div class="card slim"><h4>3 · 控制面</h4><p>鉴权、CSRF、幂等。创建 Conversation、Run、Attempt，状态 QUEUED。</p></div>
    <div class="card slim g"><h4>4 · 执行器</h4><p>领取 Run，判定 Mock／dev_host／沙箱。探针、物化 Release、签发短期令牌。</p></div>
    <div class="card slim"><h4>5 · Qwen Headless</h4><p>在宿主或沙箱里做 Agent 循环。Prompt 经 stdin。可能多次调模型，也可能调工具。</p></div>
  </div>
  <div class="col-r vlist">
    <div class="card slim p"><h4>6 · Model Gateway</h4><p>常与 API 同进程。校验短期令牌，内存解密上游 Key，转发 /v1/chat/completions。</p></div>
    <div class="card slim"><h4>7 · 上游模型</h4><p>例如 DeepSeek。每次 chat completions 做一次推理。</p></div>
    <div class="card slim o"><h4>8 · Hook／Node</h4><p>有工具时才走。PreToolUse 失败关闭。高风险走审批代理。</p></div>
    <div class="card slim g"><h4>9 · 事实源与时间线</h4><p>持久事件边读边写。界面按 DB／SSE 推进。终态之后才出结论。</p></div>
  </div>
</div>
</div>

<div class="note"><b>时序图上的入口是</b>POST runs，或 agents/{id}/tests。一个 Attempt 只有一个终态。</div>

---

<div class="title"><span class="no">03</span>时间花在哪，事件写到哪</div>
<div class="gist">这是 <em class="o">dev_host 联调</em>的体感，不是生产沙箱的承诺。持久事件<em>不含</em>逐字 assistant.delta，避免千级落盘把终态拖住。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>固定前置</h4>
    <p>探针、物化、令牌，通常亚秒到 1 秒。</p>
  </div>
  <div class="card o">
    <h4>墙钟大头</h4>
    <p>Qwen 多轮，加上游推理，有工具时再加上工具。</p>
  </div>
  <div class="card g">
    <h4>快速档</h4>
    <p>定义中心用「快速」压低 --max-tool-calls 和 --max-session-turns，用来缩短联调。</p>
    <p>这档只在 qwen_cli 上有意义。</p>
  </div>
</div>
</div>

<div class="note"><b>execution_profile</b>是 quick 或 full。direct_llm 是单次透传，不靠这两档来缩短工具循环。</div>

---

<div class="title"><span class="no">03</span>Run 状态与重试</div>
<div class="gist">活跃态和终态分开。有副作用的任务<em class="r">不自动重放</em>。取消只是停下来，<em class="o">不回滚已经发生的副作用</em>。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>活跃态</h4><p>QUEUED / STARTING / RUNNING / WAITING_APPROVAL / CANCELLING</p></div>
    <div class="card slim g"><h4>终态</h4><p>SUCCEEDED / FAILED / TIMED_OUT / CANCELLED / BLOCKED / UNCERTAIN</p></div>
    <div class="card slim o"><h4>取消与重试</h4><p>取消路径是 CANCELLING，再到 run.cancelled。显式重试只接受 FAILED、TIMED_OUT、BLOCKED。</p></div>
  </div>
  <div class="col-r vlist">
    <div class="card slim r"><h4>UNCERTAIN 先对账</h4><p>启动时扫非终态 Run。没有活跃执行权就标成 UNCERTAIN，必须先对账再处理。</p></div>
    <div class="card slim"><h4>序号不分叉</h4><p>同一 Run 内事件序号单调。生产用 PostgreSQL 行锁；SQLite 预览用写事务。</p></div>
    <div class="card slim p"><h4>幂等与 SSE</h4><p>Idempotency-Key：同键同哈希返回既有结果，哈希不同就拒绝。Last-Event-ID 对不上返回 409，强制重新对齐。</p></div>
  </div>
</div>
</div>

<div class="note"><b>事实源顺序：</b>先写 append-only 文件并复算校验，再投影到数据库。令牌只存 SHA-256(pepper+token)，运行时 settings.json 的 baseUrl 钉到 Gateway。</div>

---

<div class="title"><span class="no">04</span>目录里先认这几处</div>
<div class="gist">工作区根是 <em>f:\12-PROGRAM\AOS</em>，代码在 app/。构建和测试<em class="g">都在 app/ 下执行</em>。mydoc/ 放设计文档，包括本篇介绍。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>app/ 里和运行相关的</h4>
      <ul class="tight">
        <li><b>index / definition / ops.html</b> 三个入口</li>
        <li><b>backend/</b> FastAPI、Peewee 模型、执行器、Qwen 适配、rag_*.py、rag_worker.py、路由</li>
        <li><b>src/pages</b> define、run、ops 三套 React 页面</li>
        <li><b>package-runtime/</b> 独立 CLI、Schema、MCP 适配器和示例包</li>
        <li><b>sandbox/</b> Dockerfile、System Hook、探针、settings 模板</li>
        <li><b>acceptance/ · deploy/ · scripts/ · Makefile</b> 验收、前端镜像、e2e_preview.py 与 latency_probe.py、运维入口</li>
      </ul>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card slim"><h4>迁移与测试</h4><p>Alembic：0001 基线 → 0004 RAG 待重建配置。测试只用标准库 unittest。</p></div>
    <div class="card slim o"><h4>脚本</h4><p>scripts/ 里是 e2e_preview.py，以及 latency_probe.py（多用例延迟探测）。</p></div>
    <div class="card slim"><h4>命令不在这一节</h4><p>上游已去掉原 §5.5 常用命令。日常怎么启动写在 §6，不把旧命令清单补回来。</p></div>
  </div>
</div>
</div>

<div class="note"><b>演示账号写在 §6 开头。</b>本页不展开口令。</div>

---

<div class="title"><span class="no">05</span>版本锁定</div>
<div class="gist">上游这次写了锁定值。Qwen 用 <em>0.26.4</em>，沙箱镜像用同一标签再加 <em class="o">sha256 digest</em>。不用禁用 Hook／MCP／Skill 的 tools.executionSandbox 模式。</div>

<div class="content">
<div class="grid wrap">
  <div class="card slim"><h4>Qwen Code CLI</h4><p>0.26.4。配置渲染和事件解析按这个版本适配。禁止 latest、preview、nightly。</p></div>
  <div class="card slim"><h4>Node.js</h4><p>前端 20+。沙箱 22.x。Qwen 0.26.4 要求 &gt;= 22.0.0。</p></div>
  <div class="card slim g"><h4>Python</h4><p>3.12.x。后端和独立 CLI 都用它。独立 CLI 零第三方依赖。</p></div>
  <div class="card slim p"><h4>PostgreSQL 16 / Redis 7</h4><p>库是主数据、队列、授权和统计投影。Redis 做锁、限流、Pub/Sub，不是事实源。</p></div>
  <div class="card slim o"><h4>沙箱镜像</h4><p>ghcr.io/qwenlm/qwen-code:0.26.4，digest 锁定。</p></div>
  <div class="card slim"><h4>部署</h4><p>Linux x86_64 + Docker Compose。MVP 是单控制面节点、单 Runner、共享持久卷。</p></div>
</div>
</div>

<div class="note"><b>预览库是 SQLite</b>（./data/aos-preview.db），上游写明这不是生产方案。</div>

---

<div class="title"><span class="no">05</span>后端、前端、Hook</div>
<div class="gist">业务层用 Peewee。SQLAlchemy 只给 Alembic 当运行库。前端是三入口多页，由 <em>VITE_CENTER</em> 选择 runtime、definition 或 ops。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>后端</h4>
    <p>Python 3.12 + FastAPI：认证、RBAC、CSRF、REST、SSE、审批。</p>
    <p>httpx 负责网关和上游。错误码统一走 errors.py。测试框架只有标准库 unittest。</p>
  </div>
  <div class="card g">
    <h4>前端</h4>
    <p>React 19 + TypeScript + Vite 7。</p>
    <p>Tailwind CSS 3 + shadcn/ui。react-router 7。表单是 react-hook-form + zod。</p>
    <p>@ 指向 src/。check 是 tsc -b。</p>
  </div>
  <div class="card p">
    <h4>CLI 与 Hook</h4>
    <p>aos_agent.py 只靠标准库，诊断写 stderr，不进 JSONL。退出码遵循规范 6.4。</p>
    <p>MCP 适配器和 System Hook 都是 Node.js .cjs。</p>
    <p>PreToolUse 失败关闭。PostTool 记证据。</p>
  </div>
</div>
</div>

<div class="note"><b>npm scripts：</b>dev、build、build:definition、build:runtime、build:ops、check、lint、preview。生产开关写在安全页。</div>

---

<div class="title"><span class="no">06</span>先把 KEK 固定住</div>
<div class="gist">下面的命令都在 <em>app/</em> 里执行。演示账号是 <em class="o">admin / AOS-demo-2026!</em>。没显式设置 <em>AOS_CREDENTIAL_KEK</em> 时，开发重启会换掉进程内的随机密钥。</div>

<div class="content">
<div class="grid">
  <div class="card r">
    <h4>不固定会怎样</h4>
    <p>已存的上游密钥会解不开。</p>
    <p>要到定义中心把 API Key 重新保存一次。</p>
  </div>
  <div class="card o">
    <h4>示例值</h4>
    <p>local-dev-kek-do-not-use-in-production</p>
    <p>这是上游写在本地启动命令里的值。名字已经写明不要用于生产。</p>
  </div>
  <div class="card">
    <h4>这一节覆盖什么</h4>
    <p>统一本地启动（Agent + RAG）、独立包、静态构建，以及出问题看哪里。真实 Qwen 联调写在 6.1 的场景 B。</p>
  </div>
</div>
</div>

<div class="note"><b>启动、探测和排查看 §6.1 到 §6.4。</b>§6.1 现为统一本地启动（Agent + RAG）。</div>

---

<div class="title"><span class="no">06</span>统一本地启动（Agent + RAG）</div>
<div class="gist">流程固定为<em>公共配置 → 迁移与 API → 独立 RAG Worker → 前端</em>。三个终端都要保持运行。其他环境只改 <em>$app</em>。API 和 Worker 必须共用同一数据库、数据目录与 KEK。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>公共路径与共享配置</h4>
      <pre class="cmd">$app = "E:\Users\zhenggsh\orca\workspace\AOS\add-rag\app"
$env:AOS_DATABASE_URL = "sqlite:///$app/data/aos-preview.db"
$env:AOS_DATA_ROOT = "$app/data/agent-data"
$env:AOS_TOKEN_PEPPER = "local-test-pepper-0123456789abcdef"
$env:AOS_CREDENTIAL_KEK = "local-dev-kek-do-not-use-in-production"
$env:AOS_SESSION_SECRET = "local-test-session-0123456789abcdef"
$env:AOS_MOCK_LLM_ENABLED = "true"
$env:AOS_EXECUTOR_ENABLED = "true"</pre>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card slim"><h4>第一步</h4><p>迁移并启动 API。按场景选纯 Mock 或真实 Qwen 联调。</p></div>
    <div class="card slim g"><h4>第二步</h4><p>新终端重做公共配置，再启动一次独立 RAG Worker 并常驻。</p></div>
    <div class="card slim p"><h4>第三步</h4><p>前端二选一：Vite 开发模式，或后端静态预览。</p></div>
    <div class="card slim o"><h4>示例路径</h4><p>上游以当前 worktree 为例。换机器只改 $app。</p></div>
  </div>
</div>
</div>

<div class="note"><b>AOS_EXECUTOR_ENABLED 现在写在公共配置里，值为 true。</b>Worker 终端随后把它改成 false。</div>

---

<div class="title"><span class="no">06</span>第一步：迁移并启动 API</div>
<div class="gist">先迁移，再在 <em>127.0.0.1:8000</em> 拉起 API。执行方式按场景设置：<em class="g">纯 Mock</em>，或<em class="o">真实 Qwen 联调（dev_host）</em>。</div>

<div class="content">
<div class="vlist">
  <div class="cols" style="height:auto;">
    <div class="col-l">
      <div class="card">
        <h4>迁移并启动</h4>
        <pre class="cmd">cd "$app\backend"
python -m app.migrate
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000</pre>
      </div>
    </div>
    <div class="col-r">
      <div class="card" style="height:100%;">
        <h4>按场景设置</h4>
        <pre class="cmd"># 场景 A · 纯 Mock
$env:AOS_DEV_HOST_EXECUTION = "false"
# 场景 B · 真实 Qwen 联调
$env:AOS_DEV_HOST_EXECUTION = "true"
$env:AOS_QWEN_VERSION = (qwen --version).Trim()
$env:AOS_QWEN_REQUIRED = "false"</pre>
      </div>
    </div>
  </div>
  <div class="grid" style="height:auto;">
    <div class="card slim"><h4>版本与 PATH</h4><p>AOS_QWEN_VERSION 须与 qwen --version 一致。Qwen 不在 PATH 时，把安装目录的 bin 加进去。Windows 常见：%LOCALAPPDATA%\qwen-code\bin。</p></div>
    <div class="card slim o"><h4>热重载</h4><p>开发可用 --reload。长 Run 或延迟测试建议去掉，避免改文件时中断连接。</p></div>
    <div class="card slim r"><h4>密钥失效</h4><p>KEK 变化导致密钥解不开时，到定义中心重新保存一次上游 API Key。</p></div>
  </div>
</div>
</div>

<div class="note"><b>dev_host 只用于本机联调。</b>架构页写明它非验收、生产严禁。</div>

---

<div class="title"><span class="no">06</span>第二步：启动独立 RAG Worker</div>
<div class="gist">Worker <em>不合并进 API 进程</em>。新终端先重做公共配置，再启动一次并常驻。后续索引任务自动领取。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>启动一次即可</h4>
      <pre class="cmd">cd "$app\backend"
$env:AOS_EXECUTOR_ENABLED = "false"
python -m app.rag_worker</pre>
      <p>没有任务时会持续等待，不需要重复启动。修改 Worker 代码后需要重启该进程。</p>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card slim o"><h4>停了会怎样</h4><p>新建索引保持 QUEUED。重新启动后会自动领取。</p></div>
    <div class="card slim g"><h4>Compose</h4><p>生产基线已包含 aos-rag-worker，由 Compose 统一管理。</p></div>
    <div class="card slim"><h4>为何独立</h4><p>上游写明 Worker 不合并进 API 进程。角色页也写了当前实现选独立进程。</p></div>
  </div>
</div>
</div>

<div class="note"><b>Worker 终端要把 AOS_EXECUTOR_ENABLED 设为 false。</b>公共配置里的 true 是给 API 用的。</div>

---

<div class="title"><span class="no">06</span>第三步：选择前端启动方式</div>
<div class="gist">方式 A 是 <em>Vite 开发模式</em>，推荐连续改前端。方式 B 是<em class="o">后端静态预览</em>，用于交付或接近生产，访问的是 <em>:8000</em>。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>方式 A · Vite 开发模式</h4>
      <p>三中心共用同一服务，不固定 VITE_CENTER。支持热更新，无需每次构建。</p>
      <pre class="cmd">cd $app
Remove-Item Env:VITE_CENTER -ErrorAction SilentlyContinue
npm run dev -- --host 127.0.0.1 --port 3000</pre>
      <p class="url">http://127.0.0.1:3000/define/knowledge-bases</p>
      <p class="url">http://127.0.0.1:3000/define/providers</p>
      <p class="url">http://127.0.0.1:3000/run/agents</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card o" style="height:100%;">
      <h4>方式 B · 后端静态预览</h4>
      <p>先构建，再设置静态目录并启动 API。前端改完要重新 npm run build，并强制刷新。</p>
      <pre class="cmd">cd $app
npm run build
cd "$app\backend"
$env:AOS_PREVIEW_STATIC_DIR = "$app\dist"
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000</pre>
      <p class="url">http://127.0.0.1:8000/define/knowledge-bases</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>方式 B 访问 :8000。</b>前端修改后需要重新 npm run build 并强制刷新。三中心分目录构建写在 §6.3。</div>

---

<div class="title"><span class="no">06</span>定义中心测试，以及可选的延迟探测</div>
<div class="gist">测试页可选执行底座 <em>qwen_cli</em> 或 <em>direct_llm</em>。快速／完整只对 qwen_cli 有意义。延迟探测要先按上文开好 <em class="o">dev_host</em> 后台。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>定义中心测试</h4>
      <p>执行底座：qwen_cli 或 direct_llm。</p>
      <p>Qwen 档位：快速／完整。仅 qwen_cli 有意义。</p>
      <p>execution_profile 是 quick 或 full。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card g" style="height:100%;">
      <h4>多用例延迟探测</h4>
      <p>需已按上文开好 dev_host 后台。</p>
      <p class="url">python scripts/latency_probe.py --cases text,math,stock --profile quick --timeout 480 --json-out data/latency-report.json</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>延迟探测要先开好 dev_host 后台。</b>快速／完整只对 qwen_cli 有意义。</div>

---

<div class="title"><span class="no">06</span>独立包、静态包、出问题看哪里</div>
<div class="gist">独立包在<em>已发布的 Agent 包根目录</em>执行，不依赖 Web。静态包是交付给 nginx 的，日常调试不用。查问题按场景看终端、证据或审计。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>6.2 独立 Agent 包</h4><p class="url">python bin/aos_agent.py doctor</p><p class="url">python bin/aos_agent.py run --stdin --output jsonl</p><p class="url">python bin/aos_agent.py chat</p></div>
    <div class="card slim g"><h4>6.3 静态构建</h4><p>build:definition → dist-definition/。build:runtime → dist-runtime/。build:ops → dist-ops/。</p></div>
    <div class="card slim o"><h4>后台 / 前台</h4><p>接口报错、登录、凭证看后台终端。页面、编译、代理看前台终端。</p></div>
  </div>
  <div class="col-r vlist">
    <div class="card slim"><h4>某次 Run</h4><p>运维中心「运行证据」，或 data/agent-data/.../runs/&lt;Run&gt;/events.jsonl。</p></div>
    <div class="card slim"><h4>工具调用</h4><p>同 Agent 下 logs/tools/...。</p></div>
    <div class="card slim p"><h4>谁改了配置／审批</h4><p>运维中心「审计」。</p></div>
  </div>
</div>
</div>

<div class="note"><b>events.jsonl 是文件事实源的那一份。</b>审计不替代它，也不回显密钥。</div>

---

<div class="title"><span class="no">07</span>数据放在哪一层</div>
<div class="gist">能搬走的放<em>文件</em>，要检索和授权的放<em class="p">数据库</em>。运行事件先写文件，再投影 run_event。库不替代 Qwen 自己的会话存储。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>可移植约定</h4><p>UUID 用 36 字符。JSON 用文本字段。枚举由应用层保证。时间存 naive UTC，输出 RFC 3339。</p></div>
    <div class="card slim g"><h4>谁用哪一份</h4><p>Agent 包、测试记录、工具日志、运行证据以文件为可迁移载体。独立后台只依赖文件。库负责企业索引、权限、统计和检索。</p></div>
    <div class="card slim o"><h4>对象挂在租户下</h4><p>租户 → 用户与角色、Provider／凭证／模型、Agent。Agent 下有工作区、不可变包、工具和 Skill 绑定，再往下是会话、Run、Attempt、事件、审批和用量。</p></div>
  </div>
  <div class="col-r">
    <div class="card" style="height:100%;">
      <h4>隔离</h4>
      <p>业务对象都带 tenant_id。</p>
      <p>跨租户要共享的内容放在独立的 platform 作用域，经显式授权再发布给租户。</p>
      <p>短期模型令牌和 Hook 令牌只存 SHA-256(pepper+token)，绑到 Attempt、Provider、Model。</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>凭证表只存密文。</b>另有 encryption_key_id、key_fingerprint、env_key。读接口不回显。</div>

---

<div class="title"><span class="no">07</span>二十四张表，按层记名字</div>
<div class="gist">这里只列上游给出的表名和它站在哪一层。字段细节留在知识条目，胶片不把每一列铺开。</div>

<div class="content">
<div class="vlist">
  <div class="card slim"><h4>租户与身份 · 模型接入</h4><p>tenant、app_user、tenant_membership、auth_session。provider、provider_credential、model。</p></div>
  <div class="card slim g"><h4>定义</h4><p>tool_definition、skill、skill_version、agent、agent_package。包是冻结快照，带 package_version 和 package_digest。</p></div>
  <div class="card slim"><h4>运行</h4><p>conversation、conversation_qwen_session、run、run_attempt、run_event、approval、model_token。</p></div>
  <div class="card slim p"><h4>运维</h4><p>audit_log、tool_call_log、tool_test_call、usage_ledger、idempotency_record。</p></div>
</div>
</div>

<div class="note"><b>app_user 上的 oidc_issuer / oidc_subject 是预留 SSO</b>，不表示登录联邦已经交付。审批决定原子消费一次。</div>

---

<div class="title"><span class="no">07</span>角色，以及生成参数怎么合并</div>
<div class="gist">七个角色。生成参数两层：<em>inherit</em> 继承模型或系统默认，<em class="p">override</em> 是 Agent 覆盖。发布时把生效值和来源写进包，行为就此冻结。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>RBAC</h4>
      <div class="chips">
        <span class="chip">tenant_admin</span>
        <span class="chip g">agent_developer</span>
        <span class="chip p">agent_publisher</span>
        <span class="chip">agent_user</span>
        <span class="chip o">approver</span>
        <span class="chip">ops_viewer</span>
        <span class="chip r">auditor</span>
      </div>
      <p style="margin-top:14px;">租户管理员、智能体开发者、发布者、普通使用者、审批人、运维只读、审计员。</p>
      <p>ops_viewer 对应运维中心的只读边界。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card" style="height:100%;">
      <h4>系统内置默认</h4>
      <ul class="tight">
        <li><b>temperature</b> 0.0–2.0，默认 0.2</li>
        <li><b>top_p</b> (0, 1.0]，默认 0.95</li>
        <li><b>max_tokens</b> 1–131072，默认 4096</li>
        <li><b>timeout_ms</b> 1000–600000，默认 120000</li>
        <li><b>max_retries</b> 0–3，默认 1</li>
      </ul>
    </div>
  </div>
</div>
</div>

<div class="note"><b>写入位置：</b>package.config_snapshot 里的 generation_effective 和 generation_sources。模型没声明的项回退系统默认，Agent 覆盖优先。</div>

---

<div class="title"><span class="no">08</span>安全红线</div>
<div class="gist">密钥、Prompt、审批、重放、沙箱，这几条上游单独收成红线。唯一被点名的例外是 <em class="r">dev_host</em>，而且只限开发联调，生产严禁。</div>

<div class="content">
<div class="grid wrap">
  <div class="card slim r"><h4>密钥</h4><p>不进 Release、前端、Qwen 配置或普通日志。接口不得回显。</p></div>
  <div class="card slim"><h4>Prompt</h4><p>走 stdin。不修改 Qwen 私有 JSONL。</p></div>
  <div class="card slim o"><h4>审批</h4><p>Hook 失败关闭。决定由绑定的 Hook 或执行器原子消费一次。</p></div>
  <div class="card slim r"><h4>重放与对账</h4><p>有副作用不自动重放。UNCERTAIN 必须先对账。</p></div>
  <div class="card slim p"><h4>不许绕过沙箱</h4><p>不用 yolo，不关沙箱，也不用无沙箱宿主进程顶替。规范 7.8 的 dev_host 除外，仅联调，非验收，生产严禁。</p></div>
  <div class="card slim g"><h4>序号</h4><p>跨进程写入由 PostgreSQL 行锁协调。SQLite 预览用写事务。事件序号不得分叉。</p></div>
</div>
</div>

<div class="note"><b>生产还要求：</b>AOS_QWEN_REQUIRED=true，AOS_MOCK_LLM_ENABLED=false，沙箱镜像 digest 锁定，AOS_HOST_DATA_ROOT 为宿主机绝对路径并同路径挂入 Runner。</div>

---

<div class="title"><span class="no">08</span>收束</div>
<div class="gist">首版仍是一条闭环：定义出包，运行中心和独立后台吃同一份包，运维只读事实。现已包含<em class="g">租户 RAG 知识库</em>。其余暂不交付项仍然<em class="r">未实现</em>。</div>

<div class="content">
<div class="grid">
  <div class="card g">
    <h4>现已包含的</h4>
    <p>租户 RAG 知识库：五类切分、向量索引、多库检索、Rerank、REST 工具与 Python Skill。</p>
    <p>本地启动统一为公共配置、API、独立 RAG Worker，再选 Vite 或后端静态预览。</p>
  </div>
  <div class="card">
    <h4>图仍是这三张</h4>
    <p>四模块关系、四层架构、一次运行的时序。分层图按上游加入 RAG Worker，以及它到库和文件的连线。</p>
    <p>正文引用的截图仍是定义中心测试和运行中心工作台。</p>
  </div>
  <div class="card r">
    <h4>仍暂不交付</h4>
    <p>多 Agent 编排、Plan-Execute、Reflexive、企业长期记忆、Workflow、跨 Runner 高可用、Responses API、Anthropic／Gemini 原生协议。</p>
    <p>建设目标里的 Plan-Execute 也在这份清单里。RAG 已从该清单拿掉。</p>
  </div>
</div>
</div>

<div class="note"><b>溯源：</b>iksm/03-AOS-Project/AOS_intro.md ← zhenggsh/AOS mydoc/AOS_intro.md，commit 393aa7c60498c47d4d1a7876638d881363bd3df5。本版 v1.4.0。</div>
