---
marp: true
theme: default
paginate: true
html: true
size: 16:9
iksm-source: iksm/04-DMP-Project/DMP_intro.md
version: v1.2.0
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
<div class="sub">本机运行、单用户的大模型调用实验室</div>
<div class="meta"><span>本机 · 单用户</span><span>个人本地原型</span><span>127.0.0.1:8765</span></div>

---

<div class="title"><span class="no">00</span>这是什么</div>
<div class="gist">DMP 在<em>本机</em>、给<em class="g">单用户</em>用。打开每一次调用的原始请求、响应、耗时、Token 用量与校验结论。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>只在本机</h4>
    <p>访问地址 <b>http://127.0.0.1:8765</b>。</p>
    <p>启动是 <b>python run.py</b>，依赖见 requirements.txt。</p>
  </div>
  <div class="card g">
    <h4>逐次分析</h4>
    <p>打开大模型的调用过程。</p>
    <p>原始请求、响应、耗时、Token 用量与校验结论按每一次调用分析。</p>
  </div>
  <div class="card o">
    <h4>个人本地原型</h4>
    <p>界面标注 <b>v0.1</b>。</p>
    <p>个人本地原型，不是多租户生产系统。</p>
  </div>
  <div class="card p">
    <h4>文档中心</h4>
    <p>更细的实现说明在 <b>dmp-doc/</b>。</p>
    <p>包括架构、工作流、Workspace、技能和报告。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">01</span>难点不在发一次请求</div>
<div class="gist">大模型应用难在三件事：<em>调用形态多样</em>、<em class="o">过程无法可见</em>、<em class="r">结果不能分析</em>。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>调用形态多样</h4>
    <p>单次问答、多步审查、并行对比、工具循环（ReAct）、条件重试、计划—执行、检索增强。</p>
    <p>需要可改、可复用的流程骨架。</p>
  </div>
  <div class="card o">
    <h4>过程无法可见</h4>
    <p>SDK 与 Agent 框架会把协议、重试、工具参数包起来。</p>
    <p>排障时看不到发给模型的原始 JSON，也难以对比同一输入在不同参数或模式下的差异。</p>
  </div>
  <div class="card r">
    <h4>结果不能分析</h4>
    <p>SQL、图、向量、REST、文件、技能提示词若各自配置，实验不可复现，无法会说记录。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">01</span>四个固化对象</div>
<div class="gist">因此做成<em>可观测的本地实验室</em>。实验冻住定义，运行冻住一次执行，调用是最小记账单位。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>实验</h4>
    <p>固化提示词、模型、工作流代码与工具授权。</p>
  </div>
  <div class="card g">
    <h4>运行</h4>
    <p>不可变快照。一次运行对应一份 spec。</p>
    <p>事后改实验，不影响历史。</p>
  </div>
  <div class="card p">
    <h4>调用</h4>
    <p>最小观测单元。</p>
    <p>模型、工具、嵌入、文件、记忆都走同一套记账。</p>
  </div>
  <div class="card o">
    <h4>Workspace</h4>
    <p>单向导出。前台实验可以脱离网页独立运行，再按需回导主库。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">02</span>三条设计理念</div>
<div class="gist">打开封装，用<em>纯粹的 HTTP</em> 调用模型，把调用方式写成<em class="p">可以随时改的代码</em>。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>可观测</h4>
    <p>每一次模型和工具的调用都应留下请求、响应、输出、耗时与评价。</p>
  </div>
  <div class="card g">
    <h4>简单调用</h4>
    <p>用纯粹的 HTTP 请求调用大模型。</p>
    <p>不使用 LangChain、Google ADK 等类库。</p>
  </div>
  <div class="card p">
    <h4>模式可编程</h4>
    <p>用可编程的模式实现调用方式。</p>
    <p>随时修改，随时实验。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">03</span>十个模块</div>
<div class="gist">按用户能看见的能力和后端职责对照。中间是<em class="g">知识中心</em>：切片、试检索，再注册成工具。</div>

<div class="content">
<div class="vlist">
  <div class="grid" style="height:auto;">
    <div class="card slim"><h4>实验工作台</h4><p>提示词、参数、八种 Pattern、授权工具、运行统计。</p></div>
    <div class="card slim"><h4>调用历史</h4><p>原始报文与评价。再跑会生成新运行。</p></div>
    <div class="card slim g"><h4>模型配置</h4><p>登记 OpenAI 兼容服务。内置 demo 不可改。</p></div>
    <div class="card slim"><h4>工具中心</h4><p>引入外部工具。启用停用、默认参数、试跑、历史。</p></div>
    <div class="card slim g"><h4>知识中心</h4><p>把资料切成小块，先试检索，再注册成工具。</p></div>
  </div>
  <div class="grid" style="height:auto;">
    <div class="card slim p"><h4>技能中心</h4><p>类型为 skill 的提示词包。调用时才加载正文。</p></div>
    <div class="card slim"><h4>文档与报告</h4><p>自解释文档。对关键实验自动生成报告。</p></div>
    <div class="card slim o"><h4>执行引擎</h4><p>模型、工具、校验、文件和记忆走同一上下文。</p></div>
    <div class="card slim"><h4>Workspace</h4><p>单向导出。可脱离网页运行，再回导主库。</p></div>
    <div class="card slim r"><h4>存储与防护</h4><p>SQLite WAL。入口由 local_guard 守在本机。</p></div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">03</span>实验工作台</div>
<div class="gist">编辑提示词、系统提示、温度 / max_tokens / 超时、校验规则，以及<em>八种 LLM Pattern</em> 的工作流代码。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>写什么</h4>
    <p>提示词、系统提示、工作流代码、校验规则。</p>
    <p>勾选授权工具。</p>
  </div>
  <div class="card g">
    <h4>参数</h4>
    <p>温度、max_tokens、超时。</p>
  </div>
  <div class="card p">
    <h4>八种 Pattern</h4>
    <p>工作流代码按八种 LLM Pattern 来写。</p>
  </div>
  <div class="card o">
    <h4>保存并看统计</h4>
    <p>Ctrl+S 写库，并触发 Workspace 导出。</p>
    <p>运行后查看本次运行统计。</p>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">03</span>实验工作台</div>
<div class="gist">同一屏编辑参数、运行，并查看本次统计。保存会写出 Workspace。</div>

<div class="content">
  <img class="ui" src="assets/workspace.png" alt="实验工作台：输入参数、模型与系统提示、本次运行统计和输出" />
</div>

---

<div class="title"><span class="no">03</span>历史、模型与工具</div>
<div class="gist">调用可以回看，模型按 OpenAI 兼容服务登记，外部工具在工具中心启用。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>调用历史</h4>
    <p>按实验或全局浏览。</p>
    <p>查看原始报文，以及评价：自动 verdict，加上人工 pass/fail。</p>
    <p>载入历史输入再跑，会生成新运行，不改旧快照。</p>
  </div>
  <div class="card g">
    <h4>模型配置</h4>
    <p>登记 OpenAI 兼容服务：名称、Model ID、Base URL、API Key。</p>
    <p>内置 <b>demo</b> 不可改。</p>
  </div>
  <div class="card o">
    <h4>工具中心</h4>
    <p>支持引入外部工具。</p>
    <p>可以启用或停用、设置默认参数、手动试跑，并查看调用历史。</p>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">03</span>调用历史</div>
<div class="gist">按实验或全局查看原始报文和评价。再跑会新开一次运行。</div>

<div class="content">
  <img class="ui" src="assets/invoke_history.png" alt="调用历史：按运行查看状态、调用与评价" />
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">03</span>模型配置</div>
<div class="gist">登记 OpenAI 兼容服务。内置 demo 不可改。</div>

<div class="content">
  <img class="ui" src="assets/model.png" alt="模型配置：内置 Demo 与已登记的 OpenAI 兼容服务" />
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">03</span>工具中心</div>
<div class="gist">引入外部工具：启用停用、默认参数、手动试跑、调用历史。</div>

<div class="content">
  <img class="ui" src="assets/tool_center.png" alt="工具中心：外部工具的启用、默认参数与手动试跑" />
</div>

---

<div class="title"><span class="no">03</span>知识中心 · 切片</div>
<div class="gist">入口在左侧「知识库」。可上传 <em>txt、md、csv、json、jsonl</em>。选定切法后点「建立索引」。<em class="o">没建索引的文件不参与检索。</em></div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>按行</h4>
    <p>一行一块。</p>
    <p>适合 jsonl。</p>
  </div>
  <div class="card g">
    <h4>按条目</h4>
    <p>规章里行首的「第×条」一条一块。</p>
    <p>可附上当前章名。</p>
  </div>
  <div class="card p">
    <h4>按关键词</h4>
    <p>按关键字或正则切开。</p>
  </div>
  <div class="card o">
    <h4>按固定长度</h4>
    <p>按字数切开。</p>
    <p>可设少量重叠。</p>
  </div>
</div>
</div>

---

<!-- _class: shot -->

<div class="title"><span class="no">03</span>知识中心</div>
<div class="gist">左侧入口是「知识库」。资料切片并建立索引后，才能检索。</div>

<div class="content">
  <img class="ui" src="assets/rag_enbedding.png" alt="知识中心：左侧入口为知识库，按条目切片并建立索引" />
</div>

---

<div class="title"><span class="no">03</span>知识中心 · 检索与注册</div>
<div class="gist">先试检索。重排用<em class="o">外部服务</em>，DMP 不自带重排模型。每个知识库只注册一次。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>检索测试</h4>
    <p>索引完成后，填写查询和 topK。</p>
    <p>选择关键词、向量或混合模式。</p>
    <p>填「条目或关键字」，可以按条号直接找。</p>
  </div>
  <div class="card o">
    <h4>重排（可选）</h4>
    <p>在检索页填写外部重排服务的地址、模型名和密钥，检索时勾选「重排」。</p>
    <p>DMP 不自带重排模型。</p>
  </div>
  <div class="card g">
    <h4>注册到工具中心</h4>
    <p>每个知识库只注册一次，之后按钮显示「已注册」。</p>
    <p>实验里勾选该工具即可检索。</p>
    <p>重新建立索引后，已注册的工具自动改用新索引。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">03</span>技能、文档与报告</div>
<div class="gist">技能是类型为 <em>skill</em> 的工具。文档解释系统本身，报告总结关键实验。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card r" style="height:100%;">
      <h4>技能中心</h4>
      <p>以 SKILL.md 为核心的提示词包，可以 zip 上传，也可以粘贴新建。</p>
      <p>模型只看到 name / description，调用时才加载正文。</p>
      <p>不要把密钥写进技能正文。脱敏按字段名，认不出散文里的秘密。</p>
    </div>
  </div>
  <div class="col-r vlist">
    <div class="card g">
      <h4>文档中心</h4>
      <p>进行系统设计和能力的自解释文档。</p>
    </div>
    <div class="card p">
      <h4>实验报告</h4>
      <p>对关键实验进行总结，自动生成实验报告。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">03</span>引擎、导出与本机边界</div>
<div class="gist">工作流在<em>同一上下文</em>里执行。实验可以导出后脱离网页运行，独立运行再按需回到主库。</div>

<div class="content">
<div class="vlist">
  <div class="grid" style="height:auto;">
    <div class="card">
      <h4>执行引擎</h4>
      <p>模型、补全、Agent、工具、并行、校验、文件和记忆走同一上下文。</p>
      <p>包含 Demo，并镜像会话。</p>
    </div>
    <div class="card g">
      <h4>Worker</h4>
      <p>以子进程执行一次运行。网页按运行编号启动。</p>
      <p>也可以从导出目录运行，或独立运行。</p>
    </div>
  </div>
  <div class="grid" style="height:auto;">
    <div class="card p">
      <h4>目录里的命令</h4>
      <p>可以查看版本和状态、发起运行、看日志、调用工具。</p>
      <p>外部 Agent 按调用名桥接工具。</p>
    </div>
    <div class="card o">
      <h4>回导与防护</h4>
      <p>独立运行可按运行编号幂等回导主库。</p>
      <p>主库使用 SQLite WAL，实验和项目会落盘。local_guard 把入口守在本机。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">04</span>运行时路径</div>
<div class="gist">浏览器进本机服务，一次运行在引擎里留痕。主库是<em>权威记录</em>，Workspace 是单向导出。</div>

<div class="content">
<div class="stack">
  <div class="card"><h4>浏览器</h4><p>原生 HTML / CSS / JS。</p></div>
  <div class="card"><h4>本机入口</h4><p>HTTP，经过 local_guard，并带 X-DMP-Token。</p></div>
  <div class="card"><h4>应用</h4><p>项目、实验、模型、工具、知识中心、技能、文档、报告。</p></div>
  <div class="card"><h4>Worker</h4><p>按一次运行执行工作流，也可以只试跑工具。</p></div>
  <div class="card"><h4>引擎</h4><p>每次调用留痕。模型走 HTTP 或内置 Demo。工具须已授权。</p></div>
  <div class="card"><h4>落点</h4><p>data/dmp.sqlite3 权威记录 · data/knowledge.sqlite3 知识库索引 · workspaces/ 单向导出 · 报告 Markdown。</p></div>
</div>
</div>

---

<div class="title"><span class="no">04</span>同一套引擎</div>
<div class="gist">网页、导出目录和独立运行都进这套引擎。工作流安排调用顺序和提示，引擎守住次数、时间和是否继续。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card slim"><h4>网页运行</h4><p>主库里已有这次运行。Worker 只按运行编号执行。</p></div>
    <div class="card slim g"><h4>ws.py run / --workspace</h4><p>从目录装配 spec，在主库建一次运行。实验须仍存在。</p></div>
    <div class="card slim p"><h4>--standalone</h4><p>数据落在目录 .dmp_data/，不读写主库。运行名带「· 独立运行」。</p></div>
  </div>
  <div class="col-r vlist">
    <div class="card slim o">
      <h4>执行上限</h4>
      <p>同时最多 4 个运行。</p>
      <p>每次最多 50 次调用。</p>
      <p>整体约 180 秒。单次请求超时 1–120 秒。</p>
    </div>
    <div class="card slim">
      <h4>导演与约束</h4>
      <p>工作流是导演。引擎约束进程是否继续、第 51 次调用，以及非流式协议。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">04</span>技术栈</div>
<div class="gist">标准库优先。运行时<em class="o">没有 LLM SDK</em>。第三方依赖只有 requirements.txt 里的五条。</div>

<div class="content">
<div class="vlist">
  <div class="grid" style="height:auto;">
    <div class="card slim"><h4>Python 3 · asyncio</h4><p>标准库优先，单文件扁平模块。</p></div>
    <div class="card slim g"><h4>FastAPI + Uvicorn</h4><p>无 Docker，也不假设前面有反向代理。</p></div>
    <div class="card slim"><h4>原生 HTML / CSS / JS</h4><p>无 Node 构建，无前端框架。</p></div>
    <div class="card slim p"><h4>SQLite WAL</h4><p>dmp.sqlite3 主库。knowledge.sqlite3 知识库。sandbox.sqlite3 演示 SQL、图、向量。</p></div>
  </div>
  <div class="grid" style="height:auto;">
    <div class="card slim o"><h4>httpx</h4><p>模型走 Chat Completions，以及 REST、Neo4j、Qdrant。</p></div>
    <div class="card slim"><h4>jsonschema</h4><p>校验工具参数，以及模型可见的 schema。</p></div>
    <div class="card slim g"><h4>markdown-it-py</h4><p>渲染文档中心和实验报告。</p></div>
    <div class="card slim p"><h4>OpenSpec</h4><p>规格放在 openspec/specs/ 与 openspec/changes/。</p></div>
  </div>
  <div class="card slim r">
    <h4>五条依赖</h4>
    <p>fastapi、uvicorn、httpx、jsonschema、markdown-it-py。运行时没有 LLM SDK。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">04</span>数据记在哪里</div>
<div class="gist">主库记下<em>可编辑的实验</em>和<em class="g">不可变的运行</em>。知识库索引单独存放，和演示库里的向量分开。</div>

<div class="content">
<div class="vlist">
  <div class="grid" style="height:auto;">
    <div class="card slim">
      <h4>主库 · 权威记录</h4>
      <p>data/dmp.sqlite3。项目是文件夹。experiments.spec 是当前可编辑定义。</p>
      <p>模型档案含名称、Model ID、地址和密钥；demo 为内置。密钥明文存在本机库；导出时写成引用。</p>
    </div>
    <div class="card slim g">
      <h4>运行 · 不可变快照</h4>
      <p>一次运行一份 spec，取启动那一刻，并做脱敏。</p>
      <p>状态：running / success / error / cancelled。事后改实验不影响这次运行。</p>
    </div>
  </div>
  <div class="grid" style="height:auto;">
    <div class="card slim p">
      <h4>调用 · 最小观测单元</h4>
      <p>种类包括模型、工具、嵌入、记忆等。记下请求、响应、输出、耗时和评价。</p>
      <p>用量只出现在模型和嵌入上。失败原因会脱敏。</p>
    </div>
    <div class="card slim o">
      <h4>知识库索引</h4>
      <p>knowledge.sqlite3 存库、文件、索引版本和切片。向量是小端 float32，余弦在进程内计算。</p>
      <p>原文在 data/knowledge-files/。与 sandbox.sqlite3 里的演示向量无关。</p>
    </div>
  </div>
  <div class="card slim">
    <h4>工具实例</h4>
    <p>调用名唯一，配置按版本保存。适配类型：sqlite、graph、vector、rest、skill、file、knowledge。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">05</span>如何运行</div>
<div class="gist">三条命令在本机拉起。首次启动会建库，并创建示例项目与实验。后台要先保存实验，目录才会出现。</div>

<div class="content">
<div class="cols">
  <div class="col-l vlist">
    <div class="card">
      <h4>本机</h4>
      <p>python -m venv .venv</p>
      <p>python -m pip install -r requirements.txt</p>
      <p>python run.py</p>
      <p>浏览器打开 http://127.0.0.1:8765</p>
    </div>
    <div class="card g slim">
      <h4>建议的第一轮</h4>
      <p>先用 Demo 跑「基础问答」，再试并行模板与工具调用。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card o" style="height:100%;">
      <h4>后台</h4>
      <p>先保存实验，生成目录。</p>
      <p>python workspaces\&lt;实验ID&gt;\ws.py status</p>
      <p>python workspaces\&lt;实验ID&gt;\ws.py run</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">06</span>相关文档</div>
<div class="gist">文档中心 <em>dmp-doc/</em> 写架构、工作流、Workspace、技能和报告。AGENTS.md 写给编码代理。</div>

<div class="content">
<div class="grid wrap">
  <div class="card slim"><h4>00 系统架构设计</h4><p>Context 咽喉、completion 协议层。</p></div>
  <div class="card slim g"><h4>01 工作流语法</h4><p>Python Pattern for Calling LLM。</p></div>
  <div class="card slim"><h4>04 实验工作区</h4><p>导出目录与 ws.py。</p></div>
  <div class="card slim p"><h4>05 技能中心</h4><p>技能包约定。</p></div>
  <div class="card slim o"><h4>03 实验报告</h4><p>报告口径。</p></div>
  <div class="card slim"><h4>AGENTS.md</h4><p>面向编码代理的模块与安全约定。</p></div>
</div>
</div>

---

<div class="title"><span class="no">07</span>下一步工作</div>
<div class="gist">RAG 切分配置的效果探索<em class="g">已经完成</em>。接下来是批量实验运行，以及大模型研判结果的设计。</div>

<div class="content">
<div class="grid">
  <div class="card g">
    <h4>切分效果 · 已完成</h4>
    <p>探索 RAG 的切分配置（固定大小，按行切分）及其效果。</p>
  </div>
  <div class="card o">
    <h4>批量实验与研判</h4>
    <p>批量实验运行，大模型研判结果的设计。</p>
  </div>
</div>
</div>
