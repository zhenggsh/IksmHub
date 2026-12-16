---
marp: true
theme: default
paginate: true
html: true
size: 16:9
iksm-source: iksm/07-OBA-Project/OBA_intro.md
version: v1.0.0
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

/* ============ 左右结构 6 : 3.5 ============ */
.cols { display: flex; gap: 26px; height: 100%; }
.col-l { flex: 6; min-width: 0; }
.col-r { flex: 3.5; min-width: 0; }

/* ============ 等分列表结构 ============ */
.grid { display: flex; gap: 16px; height: 100%; }
.grid > * { flex: 1 1 0; min-width: 0; }
.grid.wrap { flex-wrap: wrap; }
.grid.wrap > * { flex: 1 1 30%; }
.vlist { display: flex; flex-direction: column; gap: 14px; height: 100%; }

/* ============ Q&A 点击揭示 ============ */
details.qa {
  background: rgba(255,255,255,.045); border: 1px solid rgba(255,255,255,.12);
  border-radius: 12px; overflow: hidden; margin: 0;
}
details.qa summary {
  cursor: pointer; list-style: none; position: relative;
  padding: 11px 46px 11px 16px; font-size: 15px; font-weight: 600; color: #dfe6ff;
  transition: color .2s;
}
details.qa summary::-webkit-details-marker { display: none; }
details.qa summary::after {
  content: "+"; position: absolute; right: 14px; top: 50%; transform: translateY(-50%);
  width: 22px; height: 22px; line-height: 20px; text-align: center;
  border-radius: 50%; border: 1px solid rgba(0,229,255,.5); color: #00e5ff;
  font-size: 16px; font-weight: 700; transition: transform .3s, background .3s;
}
details.qa summary:hover { color: #00e5ff; }
details.qa[open] summary { color: #00e5ff; }
details.qa[open] summary::after { transform: translateY(-50%) rotate(45deg); background: rgba(0,229,255,.15); }
details.qa .ans { padding: 2px 16px 12px; font-size: 14px; color: #8fd9ff; line-height: 1.55; animation: fadeUp .3s ease; }
details.qa .ans b { color: #69f0ae; }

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
</style>

<!-- _class: cover -->
<!-- _paginate: false -->

<div class="grid-bg"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>
<div class="num">07</div>
<div class="brand"><span class="dot"></span>IKSM · 知识转化</div>
<div class="ver">v1.0.0</div>

<h1>OBA</h1>
<div class="en">OSS&nbsp;&nbsp;BASED&nbsp;&nbsp;AGENT</div>
<div class="line"></div>
<div class="sub">基于 OSS 的 Agent 原生网络运维支撑系统</div>
<div class="meta"><span>iksm / 07-OBA-Project</span><span>系统 0.1.0 · 首期本地试点</span><span>Marp → HTML Slide</span></div>

---

<div class="title"><span class="no">01</span>系统名称</div>
<div class="gist">OBA（OSS based Agent）的中文名是<em>基于 OSS 的 Agent 原生网络运维支撑系统</em>。OSS 是运营支撑系统（Operations Support System）。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>站在既有 OSS 之上</h4>
    <p>在既有 OSS 数据和接口之上组织运维任务。</p>
  </div>
  <div class="card g">
    <h4>Agent 负责</h4>
    <p>规划、调用工具和验证结果。</p>
  </div>
  <div class="card o">
    <h4>人监督关键决策</h4>
    <p>运维人员监督关键决策。</p>
    <p>对应系统版本 0.1.0。运行形态是首期本地试点。</p>
    <p>模拟业务数据标记为 mc，不代表已接通现网 OSS。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>mc 只标记模拟数据。下一页是长远覆盖和首期切入，四类场景还不等于验收完成。</div>

---

<div class="title"><span class="no">01</span>长远覆盖，首期切入</div>
<div class="gist">长远目标覆盖手机移动网（<em>C</em>）、家庭宽带（<em class="g">H</em>）和企业专线（<em class="p">B</em>）。首期从<em class="o">业务平台管理域</em>切入。</div>

<div class="content">
<div class="cols">
  <div class="col-l" style="display:flex;">
    <div class="card" style="flex:1;">
      <h4>首期聚焦这四类</h4>
      <div class="chips">
        <span class="chip">网络监控</span>
        <span class="chip g">质量分析</span>
        <span class="chip p">问题定位定界</span>
        <span class="chip o">网络操作管控</span>
      </div>
      <p>首期从业务平台管理域切入，聚焦这四类。</p>
      <p>长远覆盖仍然是手机移动网（C）、家庭宽带（H）和企业专线（B）。</p>
    </div>
  </div>
  <div class="col-r" style="display:flex;">
    <div class="card r" style="flex:1;">
      <h4>试点范围，不是验收结论</h4>
      <p>四类场景是试点范围，不等同于四类均已完成验收。</p>
      <p>进度以 OpenSpec 任务清单为准。</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>任务清单在上游 openspec/changes/archive/2026-11-29-add-oba-agent-platform/tasks.md。本讲不补验收状态。</div>

---

<div class="title"><span class="no">00</span>内容地图</div>
<div class="gist">顺序跟介绍第 1–8 节：<em>名称与范围</em>，<em>背景与原则</em>，<em class="p">架构和数据</em>，再是<em class="g">技术栈、启动运维</em>和<em class="o">下一步设计</em>。</div>

<div class="content">
<div class="vlist">
  <div class="grid" style="height:auto;">
    <div class="card"><h4>01 系统名称</h4><p>OBA 是什么。C / H / B，以及四类试点场景。</p></div>
    <div class="card"><h4>02 开发背景</h4><p>跨系统查数。工具与技能。对齐方向和三件不做的事。</p></div>
    <div class="card g"><h4>03 开发原则</h4><p>人在环、能力即工具、参数、契约、信封、分阶段追溯。</p></div>
    <div class="card p"><h4>04 系统架构</h4><p>实线是当前试点链路。虚线是计划接入的外部协作。</p></div>
  </div>
  <div class="grid" style="height:auto;">
    <div class="card"><h4>05 数据结构</h4><p>领域视图和任务信封。逻辑关系，不是物理表。</p></div>
    <div class="card"><h4>06 技术栈</h4><p>Web、原生 HTTP、契约、编排适配，以及 ops。</p></div>
    <div class="card o"><h4>07 启动与运维</h4><p>本地双终端、Compose、巡检，以及正式部署前的条件。</p></div>
    <div class="card r"><h4>08 下一步</h4><p>TMF OpenAPI、能力展示、本体关系。还是设计项。</p></div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>介绍没有界面截图。架构页用卡片和叠层，不补假截图。</div>

---

<div class="title"><span class="no">02</span>数据和接口有了，闭环还没有</div>
<div class="gist">既有 OSS 已经有资源、故障、性能、工单、巡检的数据与接口。运维人员通常仍要<em class="o">跨系统查数、对照证据并判断下一步</em>。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>已有的数据与接口</h4>
    <div class="chips">
      <span class="chip">资源</span>
      <span class="chip">故障</span>
      <span class="chip">性能</span>
      <span class="chip g">工单</span>
      <span class="chip o">巡检</span>
    </div>
  </div>
  <div class="card o">
    <h4>经验不容易复用</h4>
    <p>业务平台管理域的平台类型和厂家较多。</p>
    <p>处置经验不容易在这些平台和厂家之间复用。</p>
  </div>
  <div class="card r">
    <h4>单点智能还不成闭环</h4>
    <p>已有单点智能化能力。</p>
    <p>这些能力难以直接形成跨系统闭环。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>背景只说明缺口。查询如何变成工具、流程如何变成技能，在下一页。</div>

---

<div class="title"><span class="no">02</span>工具、技能、工作台</div>
<div class="gist">常用查询能力包装成<em>标准工具</em>，运维流程组织成<em class="g">可复用技能</em>。人从工作台发起任务，查看证据和执行轨迹，并在需要时接手。</div>

<div class="content">
<div class="grid">
  <div class="card"><h4>发起任务</h4><p>人从工作台发起任务。</p></div>
  <div class="card g"><h4>查看证据</h4><p>在工作台查看证据。</p></div>
  <div class="card"><h4>查看执行轨迹</h4><p>在工作台查看执行轨迹。</p></div>
  <div class="card o"><h4>需要时接手</h4><p>需要时由运维人员接手。</p></div>
</div>
</div>

<div class="note"><b>要点：</b>接手是介绍里写明的人机分工。高危操作仍走既有审批和金库，不在这一页展开。</div>

---

<div class="title"><span class="no">02</span>对齐方向，以及三件不做的事</div>
<div class="gist">项目对齐中国移动 <em>2+5+N</em>、TM Forum <em class="p">ODA</em> 的组件化方向，服务自动驾驶网络（<em class="g">ADN</em>）。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>服务 ADN，沿组件化走</h4>
      <ul class="tight">
        <li><b>2+5+N</b> 中国移动</li>
        <li><b>ODA</b> TM Forum 的组件化方向</li>
        <li><b>ADN</b> 自动驾驶网络，是服务目标</li>
      </ul>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card r"><h4>不重建底座</h4><p>不重建 OSS 采集和资源底座。</p></div>
    <div class="card o"><h4>不替换网管</h4><p>不替换既有网管模块。</p></div>
    <div class="card p"><h4>不承载控制面</h4><p>不承载网络实时控制面。</p></div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>三件不做的事来自介绍第 2 节，不是本讲追加的范围裁剪。</div>

---

<div class="title"><span class="no">03</span>原则 · 人、工具、参数</div>
<div class="gist">前三条：<em>Agent 原生、人在环</em>，<em class="g">复用 OSS、能力即工具</em>，<em class="o">严格识别参数</em>。含义按介绍原表，不另加原则。</div>

<div class="content">
<div class="vlist">
  <div class="card">
    <h4>Agent 原生、人在环</h4>
    <div class="chips">
      <span class="chip">感知</span>
      <span class="chip">规划</span>
      <span class="chip">调用</span>
      <span class="chip g">观察</span>
      <span class="chip">验证</span>
      <span class="chip p">闭环</span>
    </div>
    <p>以任务为工作单元，组织感知、规划、调用、观察、验证和闭环。关键决策由人确认。现网高危操作只能由既有审批和金库体系执行。</p>
  </div>
  <div class="card g">
    <h4>复用 OSS、能力即工具</h4>
    <p>通过统一能力注册表管理 REST 和 MCP 查询能力。前台与模型均不直连 OSS，模型只能提交候选请求。</p>
  </div>
  <div class="card o">
    <h4>严格识别参数</h4>
    <p>必填对象缺失或有歧义时，交互任务追问，自动任务待人工澄清。不猜测，不透传原始文本。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>模型提交的是候选请求，不是对 OSS 的直接调用。后三条讲契约、门禁和交付阶段。</div>

---

<div class="title"><span class="no">03</span>原则 · 契约、门禁、追溯</div>
<div class="gist">后三条：<em>契约与规范先行</em>，<em class="p">信封与门禁分工</em>，<em class="g">可追溯、分阶段交付</em>。模拟验证不能当成现网接通。</div>

<div class="content">
<div class="vlist">
  <div class="card">
    <h4>契约与规范先行</h4>
    <p>业务规则和数据契约各有权威来源。OpenSpec 管理规格、设计、任务与实现。TypeScript 贯穿全栈，核心逻辑优先使用纯函数。</p>
  </div>
  <div class="card p">
    <h4>信封与门禁分工</h4>
    <p>大结果以摘要和受控引用返回，读取引用时重新鉴权。输出门禁检查版本、数据状态和内容合规，不能替代调用前授权。</p>
  </div>
  <div class="card g">
    <h4>可追溯、分阶段交付</h4>
    <p>保留任务轨迹、证据来源及调用审计。先用模拟数据验证闭环，再在授权环境联调。不能把模拟验证当成现网接通。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>调用前授权在能力网关。输出门禁在结果回到 API 之前。两道检查不能互相代替。</div>

---

<div class="title"><span class="no">04</span>实线 · 从人到两个出口</div>
<div class="gist">图中<em>实线</em>是当前试点链路。这一页只到工作台和 HTTP API：任务进 Agent，普通看板不进模型。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="stack">
      <div class="card" style="flex:1;"><h4>运维人员</h4><p>使用工作台，并监督关键决策。</p></div>
      <div class="card" style="flex:1;"><h4>OBA 工作台</h4><p>业务看板、Agent 中心、能力目录。</p></div>
      <div class="card" style="flex:1;"><h4>OBA HTTP API</h4><p>身份解析、工作台接口、结果信封。</p></div>
      <div class="card g" style="flex:1;"><h4>出口一 · 任务</h4><p>发起任务或读取回放，进入 Agent 编排。</p></div>
      <div class="card o" style="flex:1;"><h4>出口二 · 看板</h4><p>普通看板查询不依赖模型，直接到能力网关。</p></div>
    </div>
  </div>
  <div class="col-r">
    <div class="card" style="height:100%;">
      <h4>工作台三个入口</h4>
      <ul class="tight">
        <li><b>顶部</b> 全局入口</li>
        <li><b>业务页</b> 内嵌入口</li>
        <li><b>Agent 中心</b> 入口</li>
      </ul>
      <p>普通看板从能力网关取数，不走模型。</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>虚线的 LLM 网关和审批金库不在这条实线里，单独放在架构第三节。</div>

---

<div class="title"><span class="no">04</span>实线 · 轮询、编排、网关、门禁</div>
<div class="gist">仍是当前试点链路。编排按场景匹配技能；网关在调用前授权；输出门禁检查的是<em>已经产生的结果</em>。</div>

<div class="content">
<div class="stack">
  <div class="card o" style="flex:1;">
    <h4>定时告警轮询</h4>
    <p>查询已登记告警走能力网关，告警触发任务走 Agent。首期已实现人工触发和定时轮询。事件订阅是预留项。</p>
  </div>
  <div class="card" style="flex:1;">
    <h4>Agent 编排</h4>
    <p>全局助手 → 场景智能体 → 技能包 → 工具。按场景匹配技能并执行其中的步骤。能力请求交给网关，轨迹与证据写入数据与契约，任务结果交给输出门禁。</p>
  </div>
  <div class="card g" style="flex:1;">
    <h4>能力网关 → REST / MCP → OSS</h4>
    <p>网关负责能力登记、调用前授权、限流、脱敏、审计。适配之后到达 OSS，当前使用模拟传输。引用与调用审计登记进数据与契约。</p>
  </div>
  <div class="card p" style="flex:1;">
    <h4>输出门禁回到 API</h4>
    <p>检查版本、数据状态和内容合规，再把校验结果交回 API。数据与契约保存领域映射、任务、证据、引用与审计。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>事件订阅只标成预留，不写成已接通的第三种触发。</div>

---

<div class="title"><span class="no">04</span>虚线，以及现在实际跑在哪</div>
<div class="gist"><em class="p">虚线</em>是计划接入的外部协作。模型适配未接入主链路。审批与金库的真实接口待联调。服务端当前使用模拟身份和模拟 OSS。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card p" style="flex:1;">
      <h4>LLM 网关 · 未接入主链路</h4>
      <p>职责是提示词、知识检索、结构化候选请求。</p>
      <p>模型适配已实现，未接入主链路。模型网关模块已实现，但服务端任务仍按技能规则执行，未调用外部模型。</p>
    </div>
    <div class="card o" style="flex:1;">
      <h4>审批与金库 · 真实接口待联调</h4>
      <p>人工交接与只读核验。真实接口待联调。</p>
      <p>现网高危操作只能由既有审批和金库体系执行。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card r" style="height:100%;">
      <h4>当前服务端边界</h4>
      <ul class="tight">
        <li><b>模拟身份</b>和模拟 OSS</li>
        <li>任务、审计、门禁记录和结果引用暂存内存</li>
        <li>设计中规划 PostgreSQL；当前启动不需要数据库</li>
        <li>不能把模拟身份切换当成生产认证</li>
      </ul>
    </div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>PostgreSQL 是设计中的持久化规划，不是当前启动条件。进程重启会丢掉内存记录，写在运维节。</div>

---

<div class="title"><span class="no">05</span>领域视图是逻辑关系</div>
<div class="gist">下面是阅读代码和接口用的<em>逻辑关系</em>，不是物理数据库表。关系用介绍里的中文标签，不把图当成已落库的表结构。</div>

<div class="content">
<div class="grid wrap">
  <div class="card">
    <h4>PLATFORM</h4>
    <p>包含网元 NETWORK_ELEMENT。</p>
  </div>
  <div class="card">
    <h4>NETWORK_ELEMENT</h4>
    <p>包含模块 MODULE。作为拓扑链路 TOPOLOGY_LINK 的起点，也作为终点。</p>
  </div>
  <div class="card g">
    <h4>网元上的三类关联</h4>
    <p>关联告警 ALARM、指标观测 METRIC_OBSERVATION、工单 TICKET。</p>
  </div>
  <div class="card p">
    <h4>SOURCE_REF</h4>
    <p>告警、指标观测、工单都保留来源。</p>
  </div>
  <div class="card o">
    <h4>DomainView</h4>
    <p>组织平台、网元、模块与拓扑关系。</p>
  </div>
  <div class="card">
    <h4>ElementEvidence</h4>
    <p>按网元汇集关联告警、指标、工单和拓扑。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>字段定义以 packages/contracts/src/ 为准。业务口径以业务方确认的契约为准。告警和工单可以尚未映射到网元，下一页说明怎么处理。</div>

---

<div class="title"><span class="no">05</span>溯源、缺失映射、指标口径</div>
<div class="gist"><em>SourceRef</em> 用来源系统和源记录标识支撑溯源。映射缺失或冲突时不强行归集，未关联记录也不能当成定界证据。</div>

<div class="content">
<div class="vlist">
  <div class="card">
    <h4>来源留在 SourceRef</h4>
    <p>来源系统加上源记录标识。告警、指标观测、工单都保留这份来源。</p>
  </div>
  <div class="card o">
    <h4>告警或工单可以还没挂到网元</h4>
    <p>映射缺失或冲突时，不强行归集，也不把未关联记录当成定界证据。</p>
  </div>
  <div class="card g">
    <h4>指标要带着观测条件</h4>
    <p>保留观测时间、时间窗、单位，以及适用的基线与偏差。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>介绍只把「可以尚未映射」写在告警和工单上。指标页不另加同样的豁免。</div>

---

<div class="title"><span class="no">05</span>任务把轨迹串起来</div>
<div class="gist">场景引用<em>版本化技能</em>、声明工具依赖，并承载任务。任务记录触发来源、计划、证据、人工确认、执行轨迹和验证结果。</div>

<div class="content">
<div class="vlist">
  <div class="card">
    <h4>SCENARIO</h4>
    <div class="chips">
      <span class="chip">SKILL_REF 版本化技能</span>
      <span class="chip p">CAPABILITY 工具依赖</span>
      <span class="chip g">TASK 任务</span>
    </div>
    <p>场景引用技能，声明要哪些工具，再承载具体任务。</p>
  </div>
  <div class="card g">
    <h4>TASK 上的记录</h4>
    <div class="chips">
      <span class="chip">TRIGGER 触发来源</span>
      <span class="chip">PLAN_STEP 计划</span>
      <span class="chip p">CAPABILITY</span>
      <span class="chip g">EVIDENCE 证据</span>
      <span class="chip o">CONFIRMATION 人工确认</span>
      <span class="chip">TRACE_ENTRY 轨迹</span>
      <span class="chip r">VERIFICATION 验证</span>
    </div>
    <p>计划步骤可以调用工具。证据可以引用受控结果 REFERENCE。任务记录验证结果。</p>
  </div>
  <div class="card p">
    <h4>ENVELOPE</h4>
    <p>置顶 KEY_METADATA，并承载受控引用 REFERENCE。工具结果用信封返回，规则在下一页。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>「回放」是把这条任务记录读出来，介绍没有单独的回放实体。读取回放走 API 到 Agent 的那条实线。</div>

---

<div class="title"><span class="no">05</span>信封、元数据、mc 怎么说</div>
<div class="gist"><em>Task</em> 串起触发、计划、证据、确认、验证和回放。工具结果经 <em class="p">Envelope</em> 携带摘要、数据或受控引用。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>KeyMetadata 置顶</h4>
    <p>置顶表达三件事：版本、调用状态、数据状态。</p>
    <p>读受控引用时要重新鉴权。</p>
  </div>
  <div class="card o">
    <h4>模拟数据的固定说法</h4>
    <p>涉及模拟数据时，按约定显示：</p>
    <p>“相应结果示例（数据状态=mc 时使用）”</p>
  </div>
  <div class="card r">
    <h4>不能说成已验证通过</h4>
    <p>数据不足，或尚未核验，都不能表述为已验证通过。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>数据状态 mc 与「已验证通过」是两套判断。门禁看版本、数据状态和内容合规，仍不能替代调用前授权。</div>

---

<div class="title"><span class="no">06</span>开发技术栈</div>
<div class="gist">TypeScript 贯穿全栈。后端是 <em>Node.js 原生 HTTP</em>，介绍写明当前并非 NestJS。目录名按介绍表保留。</div>

<div class="content">
<div class="stack">
  <div class="card" style="flex:1;">
    <h4>前端 · apps/web/</h4>
    <p>React、React Router、Vite、TypeScript。</p>
  </div>
  <div class="card g" style="flex:1;">
    <h4>后端 · apps/server/</h4>
    <p>Node.js 原生 HTTP、TypeScript、OpenAPI。当前并非 NestJS 实现。</p>
  </div>
  <div class="card" style="flex:1;">
    <h4>契约与核心 · packages/contracts/ · packages/core/</h4>
    <p>Zod、TypeScript 类型与纯函数。</p>
  </div>
  <div class="card p" style="flex:1;">
    <h4>编排、模型、工具</h4>
    <p>TypeScript 任务状态机、LLM 网关模块、REST/MCP 客户端。目录是 packages/orchestrator/、packages/llm/、packages/oss-adapters/。</p>
  </div>
  <div class="card o" style="flex:1;">
    <h4>工程与部署 · ops/</h4>
    <p>npm workspaces、Vitest、GitHub Actions、Docker Compose、Nginx。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>LLM 网关模块在 packages/llm/，对应架构图里尚未接入主链路的那条虚线。有模块，不等于任务已经调用外部模型。</div>

---

<div class="title"><span class="no">07</span>本地开发</div>
<div class="gist">安装 Node.js 20 或更高版本。在仓库根目录安装依赖，再分<em>两个终端</em>启动。改了 <em class="o">OBA_PORT</em> 就要同步改 Vite 代理。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>仓库根目录</h4>
      <ul class="tight">
        <li><b>npm ci</b> 安装依赖</li>
        <li><b>npm run dev:server</b> 终端一，后端，默认端口 4000</li>
        <li><b>npm run dev:web</b> 终端二，前端，默认端口 5173</li>
      </ul>
      <p>Vite 开发代理默认指向 localhost:4000。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card g" style="height:100%;">
      <h4>三个地址</h4>
      <ul class="tight">
        <li><b>localhost:5173</b> 工作台</li>
        <li><b>localhost:4000/healthz</b> 健康检查</li>
        <li><b>localhost:4000/openapi.json</b> OpenAPI</li>
      </ul>
    </div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>命令按介绍中的 PowerShell 片段。容器模式的端口是 8080，不要和这组本地端口混在同一次启动里占住 4000。</div>

---

<div class="title"><span class="no">07</span>Docker Compose 试点</div>
<div class="gist">安装 Docker 和 Compose 插件后，在仓库根目录用 <em>ops/docker-compose.yml</em>。前三行是启动、状态和日志，<em class="r">down 只在需要停止时执行</em>。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card" style="height:100%;">
      <h4>四条命令</h4>
      <ul class="tight">
        <li><b>up --build -d</b> 启动</li>
        <li><b>ps</b> 查看状态</li>
        <li><b>logs -f server</b> 跟踪服务端日志</li>
        <li><b>down</b> 仅在需要停止时执行</li>
      </ul>
      <p>每条前面都是 docker compose -f ops/docker-compose.yml。</p>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card g">
      <h4>容器里的地址</h4>
      <p>工作台 http://localhost:8080。Nginx 代理 /api/。</p>
      <p>健康检查和 OpenAPI 仍从后端端口 4000 直接访问。</p>
    </div>
    <div class="card r">
      <h4>不要抢 4000</h4>
      <p>不要同时启动占用 4000 的本地后端和容器后端。</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>8080 是工作台入口，4000 仍是健康检查和 OpenAPI 的直接端口。介绍没有把 /healthz 改写到 8080。</div>

---

<div class="title"><span class="no">07</span>巡检与发布检查</div>
<div class="gist">四项检查都在介绍的表里。<em class="o">/healthz</em> 只说明进程还在，不说明上游 OSS 已接通。重启会丢掉内存中的记录。</div>

<div class="content">
<div class="vlist">
  <div class="grid" style="height:auto; flex:1;">
    <div class="card">
      <h4>服务存活</h4>
      <p>请求 GET /healthz，核对 status=ok 和版本。</p>
      <p>该接口只验证进程存活。</p>
    </div>
    <div class="card o">
      <h4>轮询与任务</h4>
      <p>看服务日志里的 [poll]，以及 Agent 中心的任务轨迹。</p>
      <p>OBA_POLL_INTERVAL_SECONDS 默认 60，设为 0 则停用后台调度检查。场景本身另有轮询周期。</p>
    </div>
  </div>
  <div class="grid" style="height:auto; flex:1;">
    <div class="card g">
      <h4>权限与门禁</h4>
      <p>核对能力调用审计和门禁拦截原因。</p>
      <p>npm run ci：类型检查、单元测试和门禁检查。npm run build:web 验证前端构建。</p>
    </div>
    <div class="card r">
      <h4>重启与数据保留</h4>
      <p>进程重启会丢失内存中的任务、审计、门禁记录和结果引用。</p>
      <p>不适合留存生产审计证据。</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>默认 60 秒是后台调度检查间隔，不是每个场景的轮询周期。场景周期另有配置，介绍未给出具体秒数。</div>

---

<div class="title"><span class="no">07</span>正式部署之前</div>
<div class="gist">本地试点跑通，还不等于可以部署。授权联调、口径确认和持久化都还在前面。试点<em class="r">不应直接对公网或现网开放</em>。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card">
      <h4>授权联调</h4>
      <p>统一认证，OSS REST/MCP，以及既有审批记录。都要在授权环境完成联调。</p>
    </div>
    <div class="card g">
      <h4>口径</h4>
      <p>确认资源映射与指标口径。</p>
    </div>
    <div class="card p">
      <h4>留得住</h4>
      <p>落实持久化、监控告警和备份恢复。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card r" style="height:100%;">
      <h4>进一步阅读</h4>
      <ul class="tight">
        <li><b>CHARTER.md</b> 项目宪章</li>
        <li><b>AGENTS.md</b> 执行约定</li>
        <li><b>术语表.md</b></li>
        <li><b>design.md</b> 试点技术设计</li>
      </ul>
      <p>这些文件在上游仓库，不在本胶片目录。</p>
    </div>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>试点技术设计路径为 openspec/changes/archive/2026-11-29-add-oba-agent-platform/design.md。本地试点不应直接对公网或现网开放。</div>

---

<div class="title"><span class="no">08</span>下一步设计</div>
<div class="gist">介绍第 8 节只列了三条。它们是<em class="o">下一步设计</em>，本讲不把它们写成当前试点已经交付的功能。</div>

<div class="content">
<div class="vlist">
  <div class="card" style="flex:1;">
    <h4>接口层</h4>
    <p>接口层设置，引入 TMF OpenAPI。</p>
  </div>
  <div class="card p" style="flex:1;">
    <h4>接口和能力的展示</h4>
    <p>如何在智能体周边，能看到 OSS 接口，以及 OSS 能力 URL。</p>
  </div>
  <div class="card o" style="flex:1;">
    <h4>本体关系</h4>
    <p>本体关系设计，数据结构显示。</p>
  </div>
</div>
</div>

<div class="note"><b>要点：</b>三条都保持介绍原文的粒度。没有写具体 TMF API、页面或本体模型，这里也不补。</div>

---

<div class="title"><span class="no">08</span>本讲依据</div>
<div class="gist">胶片覆盖介绍第 1–8 节。系统版本是介绍写明的 <em>0.1.0</em>，胶片版本是 <em class="g">v1.0.0</em>。没有配图可复制。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>知识文件</h4>
    <p>iksm/07-OBA-Project/OBA_intro.md</p>
    <p>架构两张 mermaid 已改写成卡片，没有另做示意图文件。</p>
  </div>
  <div class="card g">
    <h4>试点边界</h4>
    <p>模拟数据标记 mc。模型未接入主链路。高危操作仍在既有审批和金库。</p>
    <p>四类场景的进度以 OpenSpec 任务清单为准。</p>
  </div>
  <div class="card o">
    <h4>还没做进介绍的</h4>
    <p>第 8 节三条下一步：TMF OpenAPI、OSS 接口与能力 URL 的展示、本体关系与数据结构显示。</p>
  </div>
</div>
</div>

<div class="note"><b>溯源：</b>iksm/07-OBA-Project/OBA_intro.md。本工作区副本未标注源仓 commit。上游阅读：CHARTER.md、AGENTS.md、术语表.md、openspec/changes/archive/2026-11-29-add-oba-agent-platform/design.md 与 tasks.md。</div>
