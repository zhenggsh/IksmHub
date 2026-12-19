---
marp: true
theme: default
paginate: true
html: true
size: 16:9
iksm-source: iksm/04-DMP-Project/DMP_intro.md
version: v2.0.2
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

section.diagram .gist { top: 74px; font-size: 15px; }
section.diagram .content { margin: 118px 48px 36px; height: 560px; }
section.diagram pre,
section.tree pre {
  margin: 0;
  height: 100%;
  box-sizing: border-box;
  overflow: hidden;
  font-family: "WenQuanYi Micro Hei Mono", "Sarasa Mono SC", Consolas, monospace;
  font-size: 15px;
  line-height: 1.38;
  color: #d7e2ff;
  background: rgba(255,255,255,.04);
  border: 1px solid rgba(127,233,255,.22);
  border-radius: 12px;
  padding: 14px 18px;
  white-space: pre;
}
section.tree .content { margin: 148px 48px 36px; height: 520px; }
section.tree pre { font-size: 13px; line-height: 1.32; height: 100%; }
pre.spec {
  margin: 0; height: 100%; box-sizing: border-box; overflow: hidden;
  font-family: "WenQuanYi Micro Hei Mono", Consolas, monospace;
  font-size: 13px; line-height: 1.32; color: #d7e2ff;
  background: rgba(255,255,255,.04);
  border: 1px solid rgba(127,233,255,.22);
  border-radius: 12px; padding: 12px 14px; white-space: pre;
}
.card p.lead { font-size: 18px; line-height: 1.7; color: #d5ddf5; }
.grid.fit { height: auto; }
.grid.fill { height: 100%; }
.vlist.fill > .card,
.vlist.fill > .grid { flex: 1 1 0; }
</style>

<!-- _class: cover -->
<!-- _paginate: false -->

<div class="grid-bg"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>
<div class="num">04</div>
<div class="brand"><span class="dot"></span>IKSM · 知识转化</div>
<div class="ver">界面 v0.1</div>

<h1>DMP</h1>
<div class="en">DIVE&nbsp;&nbsp;MODEL&nbsp;&nbsp;PLATFORM</div>
<div class="line"></div>
<div class="sub">本机运行、单用户的大模型调用探索与测试平台</div>
<div class="meta"><span>本机 · 单用户</span><span>个人本地原型</span><span>127.0.0.1:8765</span></div>

---

<div class="title">DMP · Dive Model Platform 系统介绍</div>
<div class="gist">DMP 是一个<em>本机运行、单用户</em>的大模型调用探索与测试平台。打开大模型的调用过程，把每一次调用的原始请求、响应、耗时、Token 用量与校验结论<em class="g">逐次分析</em>。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>系统是什么</h4>
    <p class="lead">DMP 是一个本机运行、单用户的大模型调用探索与测试平台，打开大模型的调用过程，把每一次调用的原始请求、响应、耗时、Token 用量与校验结论逐次分析。</p>
  </div>
  <div class="grid">
    <div class="card">
      <h4>访问地址</h4>
      <p class="lead">http://127.0.0.1:8765（仅本机）</p>
    </div>
    <div class="card g">
      <h4>启动</h4>
      <p class="lead">python run.py</p>
      <p>依赖见 requirements.txt。</p>
    </div>
    <div class="card o">
      <h4>版本定位</h4>
      <p>个人本地原型（界面标注 v0.1），不是多租户生产系统。</p>
    </div>
  </div>
  <div class="card p">
    <h4>本文面向</h4>
    <p>更细的实现说明见文档中心 dmp-doc/（架构、工作流语法、Workspace、技能、报告等）。本文面向「系统是什么、为何这样设计、由哪些部分组成」。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">1.</span>设计背景</div>
<div class="gist">大模型应用的难点往往不在「发出一次 HTTP 请求」，而在于：<em>调用形态多样</em>、<em class="o">过程无法可见</em>、<em class="r">结果不能分析</em>。</div>

<div class="content">
<div class="grid fill">
  <div class="card">
    <h4>1. 调用形态多样</h4>
    <p class="lead">单次问答、多步审查、并行对比、工具循环（ReAct）、条件重试、计划—执行、检索增强等，需要可改、可复用的流程骨架。</p>
  </div>
  <div class="card o">
    <h4>2. 过程无法可见</h4>
    <p class="lead">SDK 与 Agent 框架会把协议、重试、工具参数包起来，排障时看不到发给模型的原始 JSON，也难以对比「同一输入、不同参数/模式」的差异。</p>
  </div>
  <div class="card r">
    <h4>3. 结果不能分析</h4>
    <p class="lead">SQL、图、向量、REST、文件、技能提示词若各自配置，实验不可复现，无法会说记录。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">1.</span>设计背景</div>
<div class="gist">DMP 因此选择做一个<em>可观测的本地实验室</em>，而不是又一个通用 Agent 框架。</div>

<div class="content">
<div class="vlist fill">
  <div class="grid">
    <div class="card">
      <h4>实验（Experiment）</h4>
      <p class="lead">用实验（Experiment）固化提示词、模型、工作流代码与工具授权。</p>
    </div>
    <div class="card g">
      <h4>运行（Run）</h4>
      <p class="lead">用运行（Run）做不可变快照，一次运行对应一份 spec，事后改实验不影响历史。</p>
    </div>
  </div>
  <div class="grid">
    <div class="card p">
      <h4>调用（Call）</h4>
      <p class="lead">用调用（Call）作为最小观测单元，模型、工具、嵌入、文件、记忆都走同一套记账。</p>
    </div>
    <div class="card o">
      <h4>Workspace 单向导出</h4>
      <p class="lead">用 Workspace 单向导出，让前台实验可以脱离网页独立运行，再按需回导主库。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">2.</span>设计理念</div>
<div class="gist"><em>2.1 可观测打开各种封装</em> · <em class="g">2.2 简单调用剥离复杂</em> · <em class="p">2.3 大模型调用模式可编程</em></div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>2.1 可观测打开各种封装</h4>
    <p class="lead">每一次模型和工具的调用都应留下请求、响应、输出、耗时与评价。</p>
    <p>SDK 与 Agent 框架会把协议、重试、工具参数包起来，排障时看不到发给模型的原始 JSON。调用（Call）作为最小观测单元，模型、工具、嵌入、文件、记忆都走同一套记账。</p>
  </div>
  <div class="card g">
    <h4>2.2 简单调用剥离复杂</h4>
    <p class="lead">使用纯粹的 HTTP 请求来调用大模型，不使用 LangChain，GoogleADK 等各种类库。</p>
    <p>大模型应用的难点往往不在「发出一次 HTTP 请求」。DMP 因此选择做一个可观测的本地实验室，而不是又一个通用 Agent 框架。</p>
  </div>
  <div class="card p">
    <h4>2.3 大模型调用模式可编程</h4>
    <p class="lead">使用可编程的模式实现大模型的调用方式，随时修改，随时实验。</p>
    <p>单次问答、多步审查、并行对比、工具循环（ReAct）、条件重试、计划—执行、检索增强等，需要可改、可复用的流程骨架。实验固化提示词、模型、工作流代码与工具授权。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">2.1</span>可观测打开各种封装</div>
<div class="gist">每一次模型和工具的调用都应留下<em>请求、响应、输出、耗时与评价</em>。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>调用过程可见</h4>
    <p class="lead">打开大模型的调用过程，把每一次调用的原始请求、响应、耗时、Token 用量与校验结论逐次分析。</p>
  </div>
  <div class="grid">
    <div class="card o">
      <h4>封装挡住原文</h4>
      <p>SDK 与 Agent 框架会把协议、重试、工具参数包起来，排障时看不到发给模型的原始 JSON，也难以对比「同一输入、不同参数/模式」的差异。</p>
    </div>
    <div class="card g">
      <h4>调用（Call）</h4>
      <p>用调用（Call）作为最小观测单元，模型、工具、嵌入、文件、记忆都走同一套记账。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">2.2</span>简单调用剥离复杂</div>
<div class="gist">使用纯粹的 <em>HTTP 请求</em>来调用大模型，不使用 LangChain，GoogleADK 等各种类库。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>纯粹的 HTTP 请求</h4>
    <p class="lead">使用纯粹的 HTTP 请求来调用大模型，不使用 LangChain，GoogleADK 等各种类库。</p>
  </div>
  <div class="grid">
    <div class="card p">
      <h4>难点不在发出请求</h4>
      <p>大模型应用的难点往往不在「发出一次 HTTP 请求」。</p>
    </div>
    <div class="card g">
      <h4>运行时没有 LLM SDK</h4>
      <p>Python 3、FastAPI + Uvicorn、原生 HTML/CSS/JS。运行时没有 LLM SDK。</p>
    </div>
  </div>
  <div class="card o">
    <h4>本地实验室</h4>
    <p>DMP 因此选择做一个可观测的本地实验室，而不是又一个通用 Agent 框架。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">2.3</span>大模型调用模式可编程</div>
<div class="gist">使用可编程的模式实现大模型的调用方式，<em>随时修改，随时实验</em>。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>可编程的调用模式</h4>
    <p class="lead">使用可编程的模式实现大模型的调用方式，随时修改，随时实验。</p>
  </div>
  <div class="card">
    <h4>调用形态多样</h4>
    <p class="lead">单次问答、多步审查、并行对比、工具循环（ReAct）、条件重试、计划—执行、检索增强等，需要可改、可复用的流程骨架。</p>
    <div class="chips">
      <span class="chip">单次问答</span>
      <span class="chip g">多步审查</span>
      <span class="chip">并行对比</span>
      <span class="chip o">工具循环（ReAct）</span>
      <span class="chip p">条件重试</span>
      <span class="chip">计划—执行</span>
      <span class="chip g">检索增强</span>
    </div>
  </div>
  <div class="grid">
    <div class="card">
      <h4>八种 LLM Pattern</h4>
      <p>实验工作台编辑八种 LLM Pattern 工作流代码。</p>
    </div>
    <div class="card p">
      <h4>实验固化</h4>
      <p>用实验（Experiment）固化提示词、模型、工作流代码与工具授权。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.</span>主要模块</div>
<div class="gist">按<em>用户可见能力</em>与<em class="p">后端职责</em>对照。</div>

<div class="content">
<div class="grid wrap">
  <div class="card slim"><h4>3.1 实验工作台</h4><p>编辑提示词、系统提示、温度 / max_tokens / 超时、校验规则、八种 LLM Pattern 工作流代码，勾选授权工具，运行并查看本次运行统计。保存会写库并触发 Workspace 导出。</p></div>
  <div class="card slim g"><h4>3.2 调用历史</h4><p>按实验或全局浏览，查看原始报文、评价（自动 verdict + 人工 pass/fail），载入历史输入再跑，生成新运行，不改旧快照。</p></div>
  <div class="card slim"><h4>3.3 模型配置</h4><p>登记 OpenAI 兼容服务（名称、Model ID、Base URL、API Key）。内置 demo 不可改。</p></div>
  <div class="card slim o"><h4>3.4 工具中心</h4><p>支持外部工具的引入，启用停用、默认参数、手动试跑、调用历史。</p></div>
  <div class="card slim p"><h4>3.5 知识中心</h4><p>把资料切成小块，先试检索，再注册成工具，给实验调用。入口在左侧「知识库」。</p></div>
  <div class="card slim"><h4>3.6 技能中心</h4><p>技能是类型为 skill 的工具实例，以 SKILL.md 为核心。模型只看到 name/description，调用时加载正文。</p></div>
  <div class="card slim g"><h4>3.7 文档中心与实验报告</h4><p>文档用于系统设计和能力的自解释。报告对关键实验进行总结并自动生成。</p></div>
  <div class="card slim"><h4>3.8 执行引擎与 Worker</h4><p>engine 提供 Context、Demo 逻辑与会话镜像。worker 是子进程入口：网页按 run_id，目录用 --workspace / --standalone。</p></div>
  <div class="card slim o"><h4>3.9 Workspace 导出与后台 CLI</h4><p>实验导出到 workspaces。ws.py 是目录根入口；tool_cli 桥接工具；workspace_cli 按 run id 回导主库。</p></div>
  <div class="card slim"><h4>3.10 存储与本机防护</h4><p>store 管理路径、SQLite WAL、建表与落盘。app 使用中间件 local_guard。</p></div>
</div>
</div>

---

<div class="title"><span class="no">3.1</span>实验工作台</div>
<div class="gist">按用户可见能力与后端职责对照。编辑提示词、系统提示、温度 / max_tokens / 超时、校验规则，以及<em>八种 LLM Pattern</em> 工作流代码。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>编辑与运行</h4>
    <p class="lead">编辑提示词、系统提示、温度 / max_tokens / 超时、校验规则、八种 LLM Pattern 工作流代码，勾选授权工具，运行并查看本次运行统计。</p>
  </div>
  <div class="grid">
    <div class="card">
      <h4>提示词与参数</h4>
      <p>编辑提示词、系统提示、温度 / max_tokens / 超时、校验规则。</p>
    </div>
    <div class="card p">
      <h4>八种 LLM Pattern</h4>
      <p>八种 LLM Pattern 工作流代码。勾选授权工具。</p>
    </div>
  </div>
  <div class="grid">
    <div class="card g">
      <h4>保存（Ctrl+S）</h4>
      <p>保存（Ctrl+S）会写库并触发 Workspace 导出。</p>
    </div>
    <div class="card o">
      <h4>本次运行统计</h4>
      <p>运行并查看本次运行统计。</p>
    </div>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">3.1</span>实验工作台</div>
<div class="gist">编辑提示词、系统提示、温度 / max_tokens / 超时、校验规则、八种 LLM Pattern 工作流代码，勾选授权工具，运行并查看本次运行统计。</div>

<div class="content">
  <img class="ui" src="assets/workspace.png" alt="实验工作台" />
</div>

---

<div class="title"><span class="no">3.2</span>调用历史</div>
<div class="gist">按实验或全局浏览，查看原始报文、评价（自动 verdict + 人工 pass/fail），载入历史输入再跑（生成新运行，不改旧快照）。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>调用历史</h4>
    <p class="lead">按实验或全局浏览，查看原始报文、评价（自动 verdict + 人工 pass/fail）、载入历史输入再跑（生成新运行，不改旧快照）。</p>
  </div>
  <div class="grid">
    <div class="card g">
      <h4>评价</h4>
      <p class="lead">自动 verdict + 人工 pass/fail。</p>
    </div>
    <div class="card o">
      <h4>载入历史输入再跑</h4>
      <p class="lead">生成新运行，不改旧快照。</p>
      <p>用运行（Run）做不可变快照，一次运行对应一份 spec，事后改实验不影响历史。</p>
    </div>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">3.2</span>调用历史</div>
<div class="gist">按实验或全局浏览，查看原始报文、评价（自动 verdict + 人工 pass/fail）、载入历史输入再跑（生成新运行，不改旧快照）。</div>

<div class="content">
  <img class="ui" src="assets/invoke_history.png" alt="调用历史" />
</div>

---

<div class="title"><span class="no">3.3</span>模型配置</div>
<div class="gist">登记 OpenAI 兼容服务（名称、Model ID、Base URL、API Key）。内置 <em>demo</em> 不可改。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>登记 OpenAI 兼容服务</h4>
    <p class="lead">登记 OpenAI 兼容服务（名称、Model ID、Base URL、API Key）。内置 demo 不可改。</p>
  </div>
  <div class="card">
    <h4>登记字段</h4>
    <p class="lead">名称、Model ID、Base URL、API Key。</p>
    <div class="chips" style="margin-top:12px;">
      <span class="chip">名称</span>
      <span class="chip g">Model ID</span>
      <span class="chip p">Base URL</span>
      <span class="chip o">API Key</span>
    </div>
  </div>
  <div class="card r">
    <h4>内置 demo</h4>
    <p class="lead">内置 demo 不可改。</p>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">3.3</span>模型配置</div>
<div class="gist">登记 OpenAI 兼容服务（名称、Model ID、Base URL、API Key）。内置 demo 不可改。</div>

<div class="content">
  <img class="ui" src="assets/model.png" alt="模型配置" />
</div>

---

<div class="title"><span class="no">3.4</span>工具中心</div>
<div class="gist">支持外部工具的引入，启用停用、默认参数、手动试跑、调用历史。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>工具中心</h4>
    <p class="lead">支持外部工具的引入，启用停用、默认参数、手动试跑、调用历史。</p>
  </div>
  <div class="card g">
    <h4>引入、启用停用、默认参数、手动试跑、调用历史</h4>
    <div class="chips" style="margin-top:12px;">
      <span class="chip">引入</span>
      <span class="chip g">启用停用</span>
      <span class="chip p">默认参数</span>
      <span class="chip o">手动试跑</span>
      <span class="chip r">调用历史</span>
    </div>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">3.4</span>工具中心</div>
<div class="gist">支持外部工具的引入，启用停用、默认参数、手动试跑、调用历史。</div>

<div class="content">
  <img class="ui" src="assets/tool_center.png" alt="工具中心" />
</div>

---

<div class="title"><span class="no">3.5</span>知识中心</div>
<div class="gist">把资料切成小块，先试检索，再注册成工具，给实验调用。入口在左侧「知识库」。<em class="o">没建索引的文件不参与检索。</em></div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>1. 上传并切片</h4>
    <p class="lead">可上传 txt、md、csv、json、jsonl。选定切法后点「建立索引」；没建索引的文件不参与检索。</p>
    <div class="chips" style="margin-top:10px;">
      <span class="chip">txt</span>
      <span class="chip">md</span>
      <span class="chip">csv</span>
      <span class="chip">json</span>
      <span class="chip">jsonl</span>
    </div>
  </div>
  <div class="grid">
    <div class="card">
      <h4>按行</h4>
      <p class="lead">一行一块，适合 jsonl。</p>
    </div>
    <div class="card g">
      <h4>按条目</h4>
      <p class="lead">规章里行首的「第×条」一条一块，可附上当前章名。</p>
    </div>
    <div class="card p">
      <h4>按关键词</h4>
      <p class="lead">按关键字或正则切开。</p>
    </div>
    <div class="card o">
      <h4>按固定长度</h4>
      <p class="lead">按字数切开，可设少量重叠。</p>
    </div>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">3.5</span>知识中心</div>
<div class="gist">把资料切成小块，先试检索，再注册成工具，给实验调用。入口在左侧「知识库」。</div>

<div class="content">
  <img class="ui" src="assets/rag_enbedding.png" alt="知识中心" />
</div>

---

<div class="title"><span class="no">3.5</span>知识中心</div>
<div class="gist">索引完成后做检索测试。重排可选，填写<em class="o">外部重排服务</em>。DMP 不自带重排模型。每个知识库只注册一次。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>2. 检索测试</h4>
    <p class="lead">索引完成后，填写查询和 topK，选择关键词、向量或混合模式。填「条目或关键字」可以按条号直接找。</p>
  </div>
  <div class="card o">
    <h4>3. 重排（可选）</h4>
    <p class="lead">在检索页填写外部重排服务的地址、模型名和密钥，检索时勾选「重排」。DMP 不自带重排模型。</p>
  </div>
  <div class="card g">
    <h4>4. 注册到工具中心</h4>
    <p class="lead">每个知识库只注册一次，之后按钮显示「已注册」。实验里勾选该工具即可检索。重新建立索引后，已注册的工具自动改用新索引。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.6</span>技能中心</div>
<div class="gist">技能是类型为 <em>skill</em> 的工具实例：以 SKILL.md 为核心的提示词包（zip 上传或粘贴新建）。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>技能是什么</h4>
    <p class="lead">技能是类型为 skill 的工具实例：以 SKILL.md 为核心的提示词包（zip 上传或粘贴新建）。</p>
  </div>
  <div class="card g">
    <h4>模型只看到 name/description</h4>
    <p class="lead">模型只看到 name/description，调用时加载正文。</p>
  </div>
  <div class="card r">
    <h4>密钥</h4>
    <p class="lead">勿在技能正文中写密钥（脱敏按字段名，认不出散文里的秘密）。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.7</span>文档中心与实验报告</div>
<div class="gist">文档：进行系统设计和能力的自解释文档。报告：对关键实验进行总结，自动生成实验报告。</div>

<div class="content">
<div class="grid fill">
  <div class="card">
    <h4>文档</h4>
    <p class="lead">进行系统设计和能力的自解释文档。</p>
    <p>更细的实现说明见文档中心 dmp-doc/（架构、工作流语法、Workspace、技能、报告等）。</p>
  </div>
  <div class="card g">
    <h4>报告</h4>
    <p class="lead">对关键实验进行总结，自动生成实验报告。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.8</span>执行引擎与 Worker</div>
<div class="gist"><em>dmp/engine.py</em> 提供 Context 与 Demo 逻辑、会话镜像。<em class="g">dmp/worker.py</em> 是子进程入口。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>dmp/engine.py</h4>
    <p class="lead">Context（ctx.llm / completion / agent / tool / parallel / check / file / memory_*）、Demo 逻辑、会话镜像。</p>
    <div class="chips" style="margin-top:12px;">
      <span class="chip">ctx.llm</span>
      <span class="chip">completion</span>
      <span class="chip">agent</span>
      <span class="chip">tool</span>
      <span class="chip p">parallel</span>
      <span class="chip g">check</span>
      <span class="chip o">file</span>
      <span class="chip r">memory_*</span>
    </div>
  </div>
  <div class="card g">
    <h4>dmp/worker.py</h4>
    <p class="lead">子进程入口。网页路径 python -m dmp.worker &lt;run_id&gt;；目录路径 --workspace / --standalone。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.9</span>Workspace 导出与后台 CLI</div>
<div class="gist">实验导出到 workspaces/&lt;id&gt;/。目录根单一入口是 <em>dmp/ws.py</em>。独立运行可按 run id 幂等回导主库。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>dmp/exporter.py</h4>
    <p class="lead">实验 → workspaces/&lt;id&gt;/（AGENTS.md、SOUL.md、IDENTITY.md、workspace.json、model.json、tools/、skills/、secrets、vendored dmp/）。</p>
  </div>
  <div class="card g">
    <h4>dmp/ws.py</h4>
    <p class="lead">目录根单一入口（version / status / run / runs / logs / tool）。</p>
  </div>
  <div class="card p">
    <h4>dmp/tool_cli.py</h4>
    <p class="lead">外部 Agent 按调用名桥接工具。</p>
  </div>
  <div class="card o">
    <h4>dmp/workspace_cli.py</h4>
    <p class="lead">standalone 运行按 run id 幂等回导主库。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.10</span>存储与本机防护</div>
<div class="gist"><em>dmp/store.py</em> 管路径常量、SQLite WAL、建表、实验/项目落盘。<em class="r">dmp/app.py</em> 中间件 local_guard。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>dmp/store.py</h4>
    <p class="lead">路径常量、SQLite WAL、建表、实验/项目落盘。</p>
    <div class="chips" style="margin-top:12px;">
      <span class="chip">路径常量</span>
      <span class="chip g">SQLite WAL</span>
      <span class="chip p">建表</span>
      <span class="chip o">实验/项目落盘</span>
    </div>
  </div>
  <div class="card r">
    <h4>dmp/app.py</h4>
    <p class="lead">中间件 local_guard。</p>
    <p>访问地址 http://127.0.0.1:8765（仅本机）。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">4.</span>系统架构</div>
<div class="gist">运行时、目录、技术栈和数据结构按原文四节展开。</div>

<div class="content">
<div class="vlist fill">
  <div class="card"><h4>4.1 运行时架构</h4><p class="lead">浏览器经 HTTP 与 local_guard 进入 FastAPI。launch 拉起 worker 子进程，引擎 Context 留痕。主库是权威记录，知识库索引单独存放，Workspace 单向导出。</p></div>
  <div class="card g"><h4>4.2 目录结构</h4><p class="lead">run.py、requirements.txt、扁平后端 dmp/、无构建前端 static/、文档中心与测试。保存实验时生成 workspaces 目录，standalone 后才出现 .dmp_data/。</p></div>
  <div class="card p"><h4>4.3 技术栈</h4><p class="lead">Python 3、FastAPI + Uvicorn、原生 HTML/CSS/JS、SQLite WAL、httpx、jsonschema、markdown-it-py、OpenSpec。运行时没有 LLM SDK。</p></div>
  <div class="card o"><h4>4.4 数据结构</h4><p class="lead">权威库记录项目、实验、模型、运行与调用。文件侧保存实验 JSON、workspace 快照、会话与报告。知识库索引在 knowledge.sqlite3。</p></div>
</div>
</div>

---

<!-- _class: diagram -->

<div class="title"><span class="no">4.1</span>运行时架构</div>
<div class="gist">浏览器经 HTTP + local_guard + X-DMP-Token 进入 dmp/app.py，再由 worker 执行，Context 留痕后落到主库、知识库索引、Workspace 与报告。</div>

<div class="content">
<pre>浏览器（static/ 原生 HTML/CSS/JS）
        │  HTTP + local_guard + X-DMP-Token
        ▼
dmp/app.py（FastAPI）
  · 项目 / 实验 / 模型 / 工具 / 知识库 / 技能 / 文档 / 报告
  · launch()：INSERT runs（脱敏 spec）→ 子进程
  · monitor：180 秒上限；取消则 kill 子进程
        │
        ▼
python -m dmp.worker &lt;run_id&gt;
  · 工具试跑：Context.tool(...)
  · 否则 exec(spec.code) → await main(ctx)
        │
        ▼
dmp/engine.py · Context
  · begin/end 留痕（calls 表）
  · 模型：httpx Chat Completions 或 Demo
  · 工具：tool_catalog 授权 + tool_adapters.REGISTRY
        │
        ├─ data/dmp.sqlite3          权威记录
        ├─ data/knowledge.sqlite3    知识库索引
        ├─ workspaces/&lt;实验ID&gt;/  单向导出（会话、记忆、文件区）
        └─ dmp-doc/reports/      报告 Markdown</pre>
</div>

---

<div class="title"><span class="no">4.1</span>运行时架构</div>
<div class="gist">同一套引擎、两条入口。执行上限：同时最多 4 个运行；每次最多 50 次调用；整体约 180 秒；单请求超时 1–120 秒。</div>

<div class="content">
<div class="vlist fill">
  <div class="grid">
    <div class="card">
      <h4>网页运行</h4>
      <p class="lead">主库已有 run 行；worker 只按 run_id 执行。</p>
    </div>
    <div class="card g">
      <h4>ws.py run / --workspace</h4>
      <p class="lead">从目录装配 spec，在主库建 run（实验须仍存在）。</p>
    </div>
    <div class="card p">
      <h4>--standalone</h4>
      <p class="lead">数据落在目录 .dmp_data/，不读写主库；运行名带「· 独立运行」。</p>
    </div>
  </div>
  <div class="card o">
    <h4>执行上限</h4>
    <p class="lead">同时最多 4 个运行；每次最多 50 次调用；整体约 180 秒；单请求超时 1–120 秒。</p>
  </div>
  <div class="card">
    <h4>工作流是「导演」</h4>
    <p class="lead">工作流是「导演」（调用顺序与提示），进程生死、第 51 次调用、非流式协议由引擎与 app.launch/monitor 约束。</p>
  </div>
</div>
</div>

---

<!-- _class: tree -->

<div class="title"><span class="no">4.2</span>目录结构</div>
<div class="gist">run.py 是 uvicorn 包装：127.0.0.1:8765。dmp/ 为后端扁平模块。data/、projects/、workspaces/ 为运行期目录（gitignore）。</div>

<div class="content">
<pre>run.py                 # uvicorn 包装：127.0.0.1:8765
requirements.txt       # fastapi / uvicorn / httpx / jsonschema / markdown-it-py
dmp/                   # 后端扁平模块
  app.py               # 路由、本机防护、子进程启动
  engine.py            # Context、校验、Demo、会话镜像
  worker.py            # 工作流子进程 / workspace / standalone
  store.py             # SQLite 与路径（ROOT / DATA / PROJECTS / WORKSPACES）
  templates.py         # 八种模式模板与 default_spec
  tool_catalog.py      # 工具实例、版本、脱敏、迁移
  tool_adapters.py     # sqlite/graph/vector/rest/skill/file/knowledge
  knowledge.py         # 知识库切片、索引与检索
  exporter.py          # 实验 → workspace
  ws.py / tool_cli.py / workspace_cli.py
  reports.py / documents.py
  data_tools.py        # 旧默认工具与演示 embedding
static/                # 无构建前端
dmp-doc/               # 文档中心 Markdown + reports/
tests/                 # pytest + Node .cjs 纯函数回归
openspec/              # 规格（changes/ 与 specs/）
mydoc/                 # 本介绍等本地文稿
data/                  # 运行期库（gitignore）
projects/              # 实验 JSON 快照（gitignore）
workspaces/            # 导出工作区（gitignore）</pre>
</div>

---

<div class="title"><span class="no">4.2</span>目录结构</div>
<div class="gist">Workspace 目录形态（保存实验时生成）。用 Workspace 单向导出，让前台实验可以脱离网页独立运行，再按需回导主库。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
<pre class="spec">workspaces/&lt;实验ID&gt;/
  AGENTS.md  SOUL.md  IDENTITY.md
  workspace.json  model.json
  tools/*.json  skills/&lt;调用名&gt;/
  ws.py  dmp/（vendored）
  secrets.local.json  sessions/
  memory/MEMORY.md  files/
  manifest.json
  requirements-workspace.txt
  .dmp_data/          # 仅 standalone 后出现</pre>
  </div>
  <div class="col-r vlist">
    <div class="card slim">
      <h4>保存实验时生成</h4>
      <p>Workspace 目录形态（保存实验时生成）。保存（Ctrl+S）会写库并触发 Workspace 导出。</p>
    </div>
    <div class="card slim g">
      <h4>导出内容</h4>
      <p>实验 → workspaces/&lt;id&gt;/（AGENTS.md、SOUL.md、IDENTITY.md、workspace.json、model.json、tools/、skills/、secrets、vendored dmp/）。</p>
    </div>
    <div class="card slim o">
      <h4>.dmp_data/</h4>
      <p>仅 standalone 后出现。数据落在目录 .dmp_data/，不读写主库。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">4.3</span>技术栈</div>
<div class="gist">运行时<em class="o">没有</em> LLM SDK。第三方依赖仅 requirements.txt 五条：fastapi / uvicorn / httpx / jsonschema / markdown-it-py。</div>

<div class="content">
<div class="vlist fill" style="gap:8px;">
  <div class="grid" style="gap:8px;">
    <div class="card slim"><h4>语言 · Python 3（asyncio）</h4><p>标准库优先，单文件扁平模块</p></div>
    <div class="card slim g"><h4>Web · FastAPI + Uvicorn</h4><p>无 Docker、无反向代理假设</p></div>
    <div class="card slim"><h4>前端 · 原生 HTML/CSS/JS</h4><p>无 Node 构建、无前端框架；tools.js 等以 // UI bindings 分隔以便 vm 测试</p></div>
  </div>
  <div class="grid" style="gap:8px;">
    <div class="card slim p"><h4>数据 · SQLite WAL</h4><p>dmp.sqlite3 主库；knowledge.sqlite3 知识库；sandbox.sqlite3 演示 SQL/图/向量</p></div>
    <div class="card slim o"><h4>HTTP 客户端 · httpx</h4><p>模型与 REST/Neo4j/Qdrant</p></div>
    <div class="card slim"><h4>校验 · jsonschema</h4><p>工具参数与模型可见 schema</p></div>
  </div>
  <div class="grid" style="gap:8px;">
    <div class="card slim g"><h4>文档渲染 · markdown-it-py</h4><p>文档中心与报告</p></div>
    <div class="card slim p"><h4>规格 · OpenSpec</h4><p>openspec/specs/ 与 openspec/changes/</p></div>
    <div class="card slim"><h4>测试 · pytest + httpx TestClient；Node 内置 assert</h4><p>DMP_DATA_DIR 隔离临时库</p></div>
  </div>
</div>
</div>
<div class="note">运行时没有 LLM SDK。第三方依赖仅 requirements.txt 五条。</div>

---

<div class="title"><span class="no">4.4</span>数据结构</div>
<div class="gist">权威库 <em>data/dmp.sqlite3</em>。experiments.spec 是当前可编辑定义（权威）。runs 是一次运行的不可变快照。calls 是最小观测单元。</div>

<div class="content">
<div class="vlist fill" style="gap:8px;">
  <div class="grid" style="gap:8px;">
    <div class="card slim">
      <h4>projects</h4>
      <p>id, name, created_at · 项目文件夹</p>
    </div>
    <div class="card slim g">
      <h4>experiments</h4>
      <p>id, project_id, name · 实验身份</p>
      <p>spec · JSON 文本，当前可编辑定义（权威）</p>
      <p>updated_at · 最近保存时间</p>
    </div>
    <div class="card slim p">
      <h4>models</h4>
      <p>id, name, model, base_url, api_key, provider</p>
      <p>模型档案；demo 为内置；key 明文存本机库</p>
    </div>
  </div>
  <div class="card slim o">
    <h4>runs（一次运行的不可变快照）</h4>
    <p>id, experiment_id, name · 运行身份；工具测试的 experiment_id 可为 NULL</p>
    <p>spec · 启动瞬间的 spec（脱敏后）　status · running / success / error / cancelled</p>
    <p>started_at, finished_at, duration_ms · 时间　error, result · 失败信息；main 返回值 JSON</p>
  </div>
  <div class="card slim">
    <h4>calls（最小观测单元）</h4>
    <p>id, run_id, name, kind, model · kind：model / tool / embedding / memory 等</p>
    <p>status, started_at, duration_ms · 执行状态与耗时　request, response, output, usage · 原始报文与用量（usage 仅 model/embedding）</p>
    <p>verdict, check_detail, manual_verdict · 自动校验与人工评价　error · 失败原因（已脱敏）</p>
    <p>parent_call_id · 多步骤工具的子调用　tool_instance_id · 关联工具实例</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">4.4</span>数据结构</div>
<div class="gist">tool_instances / tool_versions、其它表、文件系统中的结构化数据、工具适配结果，以及知识库 <em>data/knowledge.sqlite3</em>。</div>

<div class="content">
<div class="vlist fill" style="gap:8px;">
  <div class="grid" style="gap:8px;">
    <div class="card slim">
      <h4>tool_instances / tool_versions</h4>
      <p>tool_instances：id, name, call_name（唯一）, type, description, enabled, version</p>
      <p>tool_versions：(tool_id, version) → config JSON、defaults JSON</p>
    </div>
    <div class="card slim g">
      <h4>其它表</h4>
      <p>settings · 键值（迁移标记、遗留 tools 配置等）</p>
      <p>tool_run_inputs · 工具试跑明文 arguments，主键 run_id</p>
      <p>experiment_reports · 报告修订索引：run_id+revision、路径、content_sha256、source_digest</p>
    </div>
  </div>
  <div class="card slim p">
    <h4>文件系统中的结构化数据</h4>
    <p>projects/&lt;项目ID&gt;/&lt;实验ID&gt;.json · { name, spec }</p>
    <p>workspaces/.../workspace.json · experiment_id、spec、tools 列表、limits　model.json · 模型快照；key 用 { "$secret": "model.api_key" }</p>
    <p>workspaces/.../tools/&lt;call_name&gt;.json · 工具配置、defaults、model_schema　sessions/&lt;run_id&gt;/messages.jsonl · agent 对话镜像</p>
    <p>memory/MEMORY.md · ctx.memory_read/write　dmp-doc/reports/&lt;run_id&gt;/report-vN.md · 实验报告正文</p>
  </div>
  <div class="grid" style="gap:8px;">
    <div class="card slim o">
      <h4>工具适配结果</h4>
      <p>AdapterResult：value / request / response / usage / error。REGISTRY：sqlite、graph、vector、rest、skill、file、knowledge。</p>
    </div>
    <div class="card slim">
      <h4>知识库 data/knowledge.sqlite3</h4>
      <p>知识库、文件、索引版本和切片。向量以小端 float32 存在切片表里，余弦在进程内计算。原文在 data/knowledge-files/&lt;库ID&gt;/&lt;文件ID&gt;。与 sandbox.sqlite3 里的演示向量无关。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">5.</span>如何运行（摘要）</div>
<div class="gist">浏览器打开 <em>http://127.0.0.1:8765</em>。首次启动建库并创建示例项目与实验。建议先用 Demo 跑「基础问答」，再试并行模板与工具调用。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist fill">
    <div class="card">
      <h4>本机启动</h4>
      <p class="lead">python -m venv .venv</p>
      <p class="lead">python -m pip install -r requirements.txt</p>
      <p class="lead">python run.py</p>
      <p>浏览器打开 http://127.0.0.1:8765。</p>
    </div>
    <div class="card g">
      <h4>首次与建议</h4>
      <p class="lead">首次启动建库并创建示例项目与实验。建议先用 Demo 跑「基础问答」，再试并行模板与工具调用。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card o" style="height:100%;">
      <h4>后台</h4>
      <p>需先保存实验以生成目录：</p>
      <p class="lead">python workspaces\&lt;实验ID&gt;\ws.py status</p>
      <p class="lead">python workspaces\&lt;实验ID&gt;\ws.py run</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">6.</span>相关文档</div>
<div class="gist">文档中心 dmp-doc/ 写架构、工作流语法、Workspace、技能、报告。AGENTS.md 面向编码代理的模块与安全约定。</div>

<div class="content">
<div class="vlist fill">
  <div class="grid">
    <div class="card"><h4>dmp-doc/00-系统架构设计-Architecture.md</h4><p class="lead">Context 咽喉、completion 协议层</p></div>
    <div class="card g"><h4>dmp-doc/01-Python-Pattern-for-Calling-LLM.md</h4><p class="lead">工作流语法</p></div>
  </div>
  <div class="grid">
    <div class="card"><h4>dmp-doc/04-实验工作区-Workspace.md</h4><p class="lead">导出目录与 ws.py</p></div>
    <div class="card p"><h4>dmp-doc/05-技能中心-Skills.md</h4><p class="lead">技能包约定</p></div>
  </div>
  <div class="grid">
    <div class="card o"><h4>dmp-doc/03-Experiment-Reports.md</h4><p class="lead">报告口径</p></div>
    <div class="card"><h4>AGENTS.md</h4><p class="lead">面向编码代理的模块与安全约定</p></div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">7.</span>下一步工作</div>
<div class="gist">1. 探索 RAG 的切分配置（固定大小，按行切分）及其效果 — <em class="g">已完成</em>。2. 批量实验运行，大模型研判结果的设计。</div>

<div class="content">
<div class="grid fill">
  <div class="card g">
    <h4>1. 已完成</h4>
    <p class="lead">探索RAG的切分配置（固定大小，按行切分）及其效果- 已完成；</p>
  </div>
  <div class="card o">
    <h4>2.</h4>
    <p class="lead">批量实验运行，大模型研判结果的设计；</p>
  </div>
</div>
</div>
