---
marp: true
theme: default
paginate: true
html: true
size: 16:9
iksm-source: iksm/06-math-Project/math_intro.md
version: v2.0.1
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
.vlist.fill > .card, .grid.fill:not(.wrap) > .card { flex: 1 1 0; }
.cols .card { height: 100%; box-sizing: border-box; }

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

/* ============ 同小节短图文：左图约 70%，右文约 30%，顶边对齐 ============ */
.media-split {
  display: grid;
  grid-template-columns: 7fr 3fr;
  gap: 18px;
  height: 100%;
  align-items: stretch;
}
.media-split .media {
  min-width: 0;
  min-height: 0;
  height: 100%;
  display: flex;
  align-items: flex-start;
  justify-content: center;
}
.media-split .media img.ui {
  display: block;
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  object-fit: contain;
  object-position: center top;
  border-radius: 10px;
  border: 1px solid rgba(127,233,255,.28);
  box-shadow: 0 18px 48px rgba(0,0,0,.45);
}
.media-split .copy {
  min-width: 0;
  min-height: 0;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  gap: 10px;
}
.media-split .copy .card { padding: 10px 12px; }
.media-split .copy .card h4 { margin: 0 0 4px; font-size: 15px; }
.media-split .copy .card p { margin: 0; font-size: 13px; line-height: 1.4; }
</style>

<!-- _class: cover -->
<!-- _paginate: false -->

<div class="grid-bg"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>
<div class="num">06</div>
<div class="brand"><span class="dot"></span>IKSM · 知识转化</div>

<h1>数学通</h1>
<div class="en">MATH LEARNING SYSTEM</div>
<div class="line"></div>
<div class="sub">以教材为主线的知识点学习系统</div>
<div class="meta"><span>教材为主线</span><span>学习反馈可统计</span><span>统计分析找薄弱</span></div>

---

<div class="title"><span class="no">1</span>设计背景</div>
<div class="gist">数学知识点数量大、层次深。学生很难系统把握教材脉络，也很难量化每个知识点的掌握程度。</div>

<div class="content">
<div class="vlist">
  <div class="card">
    <h4>传统学习的难点</h4>
    <p>数学学科知识点数量庞大、层次嵌套深。传统学习方式中，学生很难系统地把握教材的知识脉络，也难以量化自己对每个知识点的掌握程度。</p>
    <p>大量学习记录停留在纸质笔记或零散文档中，无法沉淀为可统计、可分析的数据，也就无法针对薄弱环节进行有针对性的复习。</p>
  </div>
  <div class="card g">
    <h4>数学通要解决的问题</h4>
    <p>以教材为主线，将教材知识点组织为树状框架，配合图文详情的学习页面。</p>
    <p>把每次学习反馈（学习时间、学习时长、掌握程度）结构化存储，再通过统计分析帮助学生发现薄弱环节、进行持续巩固。</p>
  </div>
</div>
</div>
<div class="note"><b>要点：</b>学习记录要能统计、能分析，复习才能对准薄弱环节。</div>

---

<div class="title"><span class="no">2</span>设计理念</div>
<div class="gist">内容与数据分开存放，学习界面左树右图，过程和复习都落到可统计的反馈上。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>内容与数据分离</h4>
    <p>知识点框架（Excel）与知识点详情（Markdown）以文件形式存储，天然支持多课程、多教材的导入与替换。</p>
    <p>关系型数据库只存储结构索引（知识点元数据）和学习反馈两类核心数据，职责单一、易于维护。</p>
  </div>
  <div class="card p">
    <h4>左树右图、联动学习</h4>
    <p>左侧树状结构呈现教材知识点的层级脉络。</p>
    <p>右侧以 Mermaid 渲染知识点的关联图与详情，支持图形 / 原始 Markdown 两种视图，并可选只显示当前知识点或附带上下文。</p>
  </div>
  <div class="card g">
    <h4>学习过程可量化、可反馈</h4>
    <p>学生可对每个知识点记录学习时长与掌握程度（A/B/C/D/E 五档）。</p>
    <p>所有历史反馈均被保留，形成个人学习轨迹。</p>
  </div>
  <div class="card o">
    <h4>数据驱动复习</h4>
    <p>系统自动统计学习时长分布与掌握情况。对掌握程度较差的知识点（C/D/E）进行筛选，支持持续学习模式。</p>
    <p>支持随机抽取知识点进行随机学习，打破固定顺序的记忆依赖。</p>
  </div>
  <div class="card r">
    <h4>前后端分离、轻量可扩展</h4>
    <p>前端 React 单页应用，后端 Express REST API，通过 JWT 认证解耦。</p>
    <p>旧版 math-learning-system 子工程用 npm workspaces 统一管理，支持一键同时启动前后端；当前根目录主工程（NestJS + web/）使用 pnpm workspace，前后端需分别启动。</p>
  </div>
</div>
</div>
<div class="note"><b>要点：</b>旧版 math-learning-system 用 npm workspaces；当前根目录主工程是 NestJS + web/，使用 pnpm workspace。</div>

---

<div class="title"><span class="no">3</span>主要模块</div>
<div class="gist">五个模块覆盖教材维护、知识点学习、推荐学习、学习反馈和统计分析。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>教材管理模块</h4>
    <p>上传 xlsx 知识点框架和 md 知识点详情，解析 Excel 入库，管理教材文件。</p>
    <p>面向教师和管理员维护教材及知识点框架，学生可以查看教材基本信息。</p>
  </div>
  <div class="card p">
    <h4>知识点学习模块</h4>
    <p>按教材展示知识点结构，阅读与维护知识点学习内容。</p>
    <p>面向学生，提供按教材组织的阅读、检索和辅助答疑环境。</p>
  </div>
  <div class="card g">
    <h4>智能学习模块</h4>
    <p>根据学习情况推荐学习内容，提供多种个性化学习模式。</p>
    <p>根据学生的学习历史和掌握情况，推荐接下来要学习的内容。</p>
  </div>
  <div class="card o">
    <h4>学习反馈模块</h4>
    <p>提交学习反馈（时长/掌握度/备注），查询个人反馈及知识点反馈历史。</p>
    <p>记录每次学习后的真实收获，形成可追溯的个人学习轨迹。</p>
  </div>
  <div class="card r">
    <h4>统计分析模块</h4>
    <p>学习情况统计、掌握情况分析、薄弱点识别与数据导出。</p>
    <p>为学生和教师提供学习数据的图表化统计与分析，帮助定位薄弱环节、评估学习效果。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.1</span>教材管理模块</div>
<div class="gist">面向教师和管理员维护教材及知识点框架。上传后解析框架，并支持同步与刷新。</div>

<div class="content">
<div class="media-split">
  <div class="media"><img class="ui" src="assets/books.png" alt="教材管理" /></div>
  <div class="copy">
    <div class="card slim">
      <h4>上传教材</h4>
      <p>上传 Excel 或 CSV 框架，以及 Markdown 详情；也可只上传框架文件。</p>
    </div>
    <div class="card slim p">
      <h4>自动生成知识点结构</h4>
      <p>解析框架，校验编号和层级，生成知识点目录与内容索引。</p>
    </div>
    <div class="card slim g">
      <h4>同步与刷新</h4>
      <p>一键同步全部教材，识别新增、修改和已移除的文件；也可单独刷新一本教材。</p>
    </div>
  </div>
</div>
</div>
<div class="note"><b>要点：</b>学生可以查看教材基本信息。</div>

---

<div class="title"><span class="no">3.1</span>教材管理模块</div>
<div class="gist">教材可删除、预览和下载，也可核对磁盘文件与系统内容的差异并扩充知识点。</div>

<div class="content">
<div class="media-split">
  <div class="media"><img class="ui" src="assets/book_details.png" alt="教材详情" /></div>
  <div class="copy">
    <div class="card slim">
      <h4>教材维护</h4>
      <p>删除不再使用的教材及其关联内容。</p>
    </div>
    <div class="card slim p">
      <h4>文件预览与下载</h4>
      <p>在线查看框架表格（含工作表）和详情 Markdown 原文，并可下载原始文件。</p>
    </div>
    <div class="card slim o">
      <h4>差异核对与扩充</h4>
      <p>对比磁盘文件与系统内知识点，展示分歧报告；可按新文件校验并扩充，也可直接编辑详情并保存。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.2</span>知识点学习模块</div>
<div class="gist">面向学生，按教材组织阅读、检索和知识点维护。</div>

<div class="content">
<div class="media-split">
  <div class="media"><img class="ui" src="assets/study_treeview.png" alt="知识点目录导航" /></div>
  <div class="copy">
    <div class="card slim">
      <h4>目录导航</h4>
      <p>按层级树展示框架，支持定位、展开折叠、面包屑，以及上一个或下一个知识点。</p>
    </div>
    <div class="card slim p">
      <h4>内容阅读</h4>
      <p>展示公式、关系图和流程图，可在图文预览、概览和原始 Markdown 间切换。</p>
    </div>
    <div class="card slim g">
      <h4>多栏与维护</h4>
      <p>可调整或隐藏目录和内容区。按权限可新增下级、编辑标题与属性、删除知识点。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.2</span>知识点学习模块</div>
<div class="gist">学习过程中可随时唤起 AI 学习助手，围绕当前知识点提问和追问。</div>

<div class="content">
<div class="media-split">
  <div class="media"><img class="ui" src="assets/ai_assistant2.png" alt="AI 学习助手" /></div>
  <div class="copy">
    <div class="card slim">
      <h4>提问与追问</h4>
      <p>围绕当前知识点提问，并进行多轮追问。</p>
    </div>
    <div class="card slim p">
      <h4>推荐问题</h4>
      <p>可查看推荐问题，再继续追问。</p>
    </div>
    <div class="card slim g">
      <h4>重新生成与评价</h4>
      <p>对不满意的回答可重新生成，并对回答评价有帮助或无帮助。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.3</span>智能学习模块</div>
<div class="gist">根据学习历史和掌握情况，推荐接下来要学习的内容。主要有三种学习模式。</div>

<div class="content">
<div class="media-split">
  <div class="media"><img class="ui" src="assets/ai_study.png" alt="智能学习" /></div>
  <div class="copy">
    <div class="card slim">
      <h4>薄弱点优先</h4>
      <p>优先挑选掌握较差或长时间未复习的知识点。</p>
    </div>
    <div class="card slim p">
      <h4>按重要性</h4>
      <p>结合 A 必须掌握、B 重要、C 补充，和当前掌握情况安排顺序。</p>
    </div>
    <div class="card slim g">
      <h4>随机学习</h4>
      <p>在范围内随机抽取，适合日常自测和抽查。</p>
    </div>
    <div class="card slim o">
      <h4>推荐与统计</h4>
      <p>按时长、频率、最近学习和掌握变化调整优先级，并概览各模式的使用与推荐。</p>
    </div>
  </div>
</div>
</div>
<div class="note"><b>要点：</b>动态推荐会避免短时间内重复推荐刚学过的内容。</div>

---

<div class="title"><span class="no">3.4</span>学习反馈模块</div>
<div class="gist">记录每次学习后的真实收获，形成可追溯的个人学习轨迹。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>提交学习反馈</h4>
    <p>学习完一个知识点后，可填写本次学习时长（分钟）、掌握程度自评（A～E 五档）以及文字备注。</p>
    <p>系统自动关联当前学生和当前知识点。</p>
  </div>
  <div class="card p">
    <h4>个人反馈历史查询</h4>
    <p>查看自己提交过的全部学习反馈记录，按条件筛选和回顾。</p>
  </div>
  <div class="card g">
    <h4>知识点反馈历史查询</h4>
    <p>查看某一个具体知识点下自己提交过的历次反馈，直观对比该知识点掌握程度的变化过程。</p>
  </div>
  <div class="card o">
    <h4>支撑后续分析与推荐</h4>
    <p>所有学习反馈作为后续智能推荐顺序和学习统计分析的统一数据来源。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">3.5</span>统计分析模块</div>
<div class="gist">为学生和教师提供图表化统计，帮助定位薄弱环节、评估学习效果。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>个人学习概览</h4>
    <p>汇总学生的学习总时长、学习频次和整体掌握概况。</p>
  </div>
  <div class="card p">
    <h4>掌握情况分析</h4>
    <p>统计各掌握程度等级的占比分布，筛选出掌握不佳的薄弱知识点清单。</p>
  </div>
  <div class="card g">
    <h4>学习趋势与进度跟踪</h4>
    <p>展示一段时间内的学习变化趋势，跟踪已学知识点数量和整体学习进度，并可按教材汇总查看。</p>
  </div>
  <div class="card o">
    <h4>班级统计分析（教师）</h4>
    <p>查看班级整体学习概览、各知识点的掌握热度对比、学生之间的学习情况横向对比，以及学生个体学习明细。</p>
  </div>
  <div class="card r">
    <h4>条件筛选与数据导出</h4>
    <p>支持按教材、时间范围等条件筛选统计结果。</p>
    <p>教师可将学习记录导出为 Excel 或 CSV 表格文件，便于线下汇总和存档。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">4</span>系统架构</div>
<div class="gist">系统采用经典的前后端分离三层架构。客户端、服务端，以及数据与文件存储分开。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>4.1 系统架构</h4>
    <p>客户端是 React SPA（Vite）。架构图中的服务端写明为 Express 旧版子工程，端口 3001。</p>
    <p>数据在 PostgreSQL，教材文件在 uploads/。客户端以 HTTP + JWT 访问服务端。</p>
  </div>
  <div class="card p">
    <h4>4.2 目录结构</h4>
    <p>旧版 math-learning-system 的根工程用 npm workspaces 和 concurrently 统一脚本。</p>
    <p>client 是 React + TypeScript + Vite 前端，server 是 Express + TypeScript 后端。</p>
  </div>
  <div class="card g">
    <h4>4.3 技术栈</h4>
    <p>前端包括 React、TypeScript、Vite、React Router、Ant Design、Zustand、Axios 和 Mermaid。</p>
    <p>后端包括 Express、Prisma、PostgreSQL、JWT、Multer、xlsx 和 marked。</p>
  </div>
  <div class="card o">
    <h4>4.4 数据结构</h4>
    <p>数据库共 4 张表：users、textbooks、knowledge_points、study_feedbacks。</p>
    <p>知识点详情正文不存数据库，以 Markdown 文件存于 uploads/。</p>
  </div>
</div>
</div>
<div class="note"><b>要点：</b>架构图中的服务端写明为 Express 旧版子工程，端口 3001。</div>

---

<div class="title"><span class="no">4.1</span>系统架构</div>
<div class="gist">客户端经 HTTP 与 JWT 访问服务端。服务端用 Prisma 访问数据库，用 Multer 接收上传文件。</div>

<div class="content">
<div class="grid">
  <div class="card">
    <h4>客户端 React SPA（Vite）</h4>
    <p>页面层：Login / Register / Dashboard / Study / Analysis。</p>
    <p>状态层：Zustand（authStore）。</p>
    <p>组件层：Navbar 等。</p>
    <p>网络层：axios 请求 /api/**。</p>
    <p>页面层流向状态层，再流向网络层。</p>
  </div>
  <div class="card p">
    <h4>服务端 Express 旧版子工程</h4>
    <p>端口 3001。</p>
    <p>中间件：CORS / express.json / JWT 认证。</p>
    <p>路由层：/api/auth · /api/textbooks · /api/knowledge-points · /api/feedback · /api/analysis。</p>
    <p>静态资源 /uploads/**，提供教材 xlsx/md 文件。</p>
    <p>中间件之后进入路由，再提供静态资源。</p>
  </div>
  <div class="card g">
    <h4>数据与文件存储</h4>
    <p>PostgreSQL 保存 users / textbooks / knowledge_points / study_feedbacks。</p>
    <p>uploads/ 本地文件目录：xlsx 为知识点框架，md 为知识点详情（mermaid / LaTeX）。</p>
    <p>服务端经 Prisma ORM 访问数据库，经 Multer 文件上传写入 uploads/。</p>
  </div>
</div>
</div>
<div class="note"><b>要点：</b>客户端到服务端使用 HTTP + JWT（Bearer）。</div>

---

<div class="title"><span class="no">4.1</span>系统架构</div>
<div class="gist">核心数据流分三步：导入教材、按树学习并留下反馈、再聚合分析。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>导入</h4>
    <p>管理员或用户在 Dashboard 上传一对文件（xlsx + md）。</p>
    <p>服务端解析 Excel，生成知识点树并入库。</p>
  </div>
  <div class="card p">
    <h4>学习</h4>
    <p>Study 页左侧加载知识点树。点击节点后请求知识点详情，右侧进行知识点渲染。</p>
    <p>学生填写学习反馈：时长、掌握度 A~E 和备注。</p>
  </div>
  <div class="card g">
    <h4>分析</h4>
    <p>Analysis 页聚合当前用户的反馈数据。</p>
    <p>输出学习时长、掌握度分布、薄弱知识点（C/D/E）列表与随机知识点。</p>
  </div>
</div>
</div>

---

<!-- _class: tree -->

<div class="title"><span class="no">4.2</span>目录结构</div>
<div class="gist">旧版 math-learning-system：根工程统一脚本，client 为前端，server 为后端。</div>

<div class="content">
<pre>math-learning-system/
├── package.json              # 根工程，npm workspaces + concurrently
├── client/                   # 前端 React + TypeScript + Vite
│   ├── index.html
│   ├── vite.config.ts
│   ├── package.json
│   └── src/
│       ├── main.tsx          # 应用入口
│       ├── App.tsx           # 路由与登录态守卫
│       ├── pages/            # Login / Register / Dashboard / Study / Analysis
│       ├── components/       # Navbar 等通用组件
│       ├── store/            # Zustand 状态（authStore）
│       ├── types/            # TypeScript 类型
│       └── utils/            # api.ts，axios 封装
└── server/                   # 后端 Express + TypeScript
    ├── prisma/               # schema.prisma 与 migrations
    ├── uploads/              # 上传的教材文件（xlsx / md）
    └── src/                  # 入口、路由、JWT 中间件、prisma 客户端</pre>
</div>

---

<div class="title"><span class="no">4.3</span>技术栈</div>
<div class="gist">前端负责界面、路由和请求；后端提供 REST API、认证、解析和文件上传。</div>

<div class="content">
<div class="cols">
  <div class="col-l">
    <div class="card">
      <h4>前端</h4>
      <p>React ^18.2：UI 框架。</p>
      <p>TypeScript ^5.3：类型安全。</p>
      <p>Vite ^5.0：构建与开发服务器。</p>
      <p>React Router ^6.20：前端路由。</p>
      <p>Ant Design ^5.12：UI 组件库。</p>
      <p>Zustand ^4.4：轻量状态管理。</p>
      <p>Axios ^1.6：HTTP 请求。</p>
      <p>Mermaid ^10.6：知识点关联图渲染。</p>
    </div>
  </div>
  <div class="col-r">
    <div class="card p">
      <h4>后端</h4>
      <p>Node.js + Express ^4.18：Web 框架 / REST API。</p>
      <p>TypeScript ^5.3：类型安全，tsx watch 热重载。</p>
      <p>Prisma ^5.7：ORM 与数据库迁移。PostgreSQL：关系型数据库。</p>
      <p>jsonwebtoken + bcryptjs ^9 / ^2：JWT 认证与密码加密。</p>
      <p>Multer ^1.4：多文件上传。xlsx ^0.18：解析知识点框架 Excel。</p>
      <p>marked ^11.1：Markdown 渲染。</p>
      <p>CORS / dotenv / uuid：跨域 / 环境变量 / 文件命名。</p>
    </div>
  </div>
</div>
</div>

---

<div class="title"><span class="no">4.4</span>数据结构</div>
<div class="gist">数据库共 4 张表。教材包含知识点，学生和知识点各自对应多条学习反馈。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>users</h4>
    <p>id 自增。username 唯一，email 唯一。</p>
    <p>password 经 bcrypt 加密。另有 createdAt、updatedAt。</p>
  </div>
  <div class="card p">
    <h4>textbooks</h4>
    <p>id 自增。title 标题，subject 学科，course 课程。</p>
    <p>xlsxPath 为知识点框架文件路径，mdPath 为知识点详情文件路径。</p>
  </div>
  <div class="card g">
    <h4>knowledge_points</h4>
    <p>textbookId 所属教材，sectionId 章节编号。</p>
    <p>level1 一级知识点；level2、level3 可空。definition、properties 可空。orderIndex 为树内排序序号。</p>
  </div>
  <div class="card o">
    <h4>study_feedbacks</h4>
    <p>userId 学生，knowledgePointId 知识点。studyDate 默认当前时间。</p>
    <p>studyDuration 学习时长，masteryLevel 为 A/B/C/D/E，notes 备注可空。</p>
  </div>
</div>
</div>
<div class="note"><b>要点：</b>关系为教材 1:N 知识点，用户与知识点均 1:N 反馈；知识点与反馈级联删除。</div>

---

<div class="title"><span class="no">4.4</span>数据结构</div>
<div class="gist">同一教材下章节编号唯一。详情正文不进数据库，以 Markdown 文件保存。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>章节编号唯一</h4>
    <p>knowledge_points 存在唯一约束 @@unique([textbookId, sectionId])，保证同一教材下章节编号唯一。</p>
  </div>
  <div class="card p">
    <h4>树状层级</h4>
    <p>level1 必填，level2 / level3 可空，用于承载树状层级。orderIndex 控制同层排序。</p>
  </div>
  <div class="card g">
    <h4>详情正文在文件中</h4>
    <p>知识点详情正文不存数据库，以 Markdown 文件存于 uploads/，通过 Mermaid 图 + LaTeX 公式呈现。</p>
  </div>
  <div class="card o">
    <h4>级联删除</h4>
    <p>users、textbooks 与 knowledge_points、study_feedbacks 之间均为级联删除（onDelete: Cascade）。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">5</span>运行和维护</div>
<div class="gist">当前主工程在仓库根目录运行，前端与后端分开启动。维护命令也在仓库根目录执行。</div>

<div class="content">
<div class="grid fill">
  <div class="card">
    <h4>5.1 启动指令</h4>
    <p>当前主工程在仓库根目录运行，前端与后端开两个终端分别启动。</p>
    <p>后端 pnpm dev:server，NestJS watch，端口 3073。前端 pnpm dev，Vite，端口 5173。</p>
    <p>根目录的 pnpm dev 或 npm run dev 只启动前端，不会启动后端。</p>
    <p>旧版 math-learning-system 子工程进入该目录执行 npm run dev，同时启动 Express 后端 3001 和 client 前端 5173。</p>
  </div>
  <div class="card p">
    <h4>5.2 维护工具</h4>
    <p>命令均在仓库根目录执行。</p>
    <p>数据库维护包括 Prisma Studio、migrate status、migrate dev 和 prisma generate。</p>
    <p>依赖与代码质量维护包括 pnpm install、typecheck、lint 和 test。</p>
    <p>修改 schema.prisma 后需迁移并 generate，然后重启后端。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">5.1</span>启动指令</div>
<div class="gist">当前主工程开两个终端：一个启动后端，一个启动前端。首次或结构变更后先做一次初始化。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>后端</h4>
    <p>终端 1：pnpm dev:server。NestJS watch 热重载，端口 3073。</p>
    <p>地址 http://localhost:3073。Swagger 接口文档 http://localhost:3073/api。端口由 server/.env 的 PORT 配置。</p>
  </div>
  <div class="card p">
    <h4>前端</h4>
    <p>终端 2：pnpm dev。Vite 开发服务器，端口 5173。</p>
    <p>地址 http://localhost:5173。后端请求地址由 web/.env 的 VITE_API_BASE_URL 配置，修改后需重启前端。</p>
  </div>
  <div class="card o">
    <h4>只启动前端</h4>
    <p>根目录的 pnpm dev（或 npm run dev）只启动前端，不会启动后端。</p>
  </div>
  <div class="card g">
    <h4>首次初始化</h4>
    <p>首次启动，或刚同步新代码、数据库结构变更后，先执行一次：</p>
    <p>pnpm install</p>
    <p>pnpm --filter server exec prisma migrate deploy</p>
    <p>pnpm --filter server exec prisma generate</p>
  </div>
  <div class="card r">
    <h4>旧版子工程</h4>
    <p>旧版 math-learning-system/ 如需启动：进入该目录执行 npm run dev。</p>
    <p>同时启动 Express 后端 3001 和 client 前端 5173。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">5.2</span>维护工具</div>
<div class="gist">以下命令均在仓库根目录执行，用于数据库、依赖和代码质量维护。</div>

<div class="content">
<div class="grid wrap fill">
  <div class="card">
    <h4>数据库维护</h4>
    <p>pnpm --filter server exec prisma studio：浏览器可视化查看或编辑数据。</p>
    <p>prisma migrate status：检查数据库迁移是否与代码一致。</p>
    <p>prisma migrate dev：修改 schema.prisma 后创建并应用新迁移。</p>
    <p>prisma generate：重新生成 Prisma Client。</p>
  </div>
  <div class="card p">
    <h4>依赖与代码质量</h4>
    <p>pnpm install：安装或补齐依赖软链接，遇到找不到 xlsx 等包时使用。</p>
    <p>pnpm typecheck：TypeScript 类型检查（前后端）。</p>
    <p>pnpm lint：ESLint 代码规范检查。</p>
    <p>pnpm test：单元测试（前端 Vitest / 后端 Jest）。</p>
  </div>
  <div class="card o">
    <h4>改 schema 之后</h4>
    <p>修改 schema.prisma 后需依次执行 migrate dev（或 migrate deploy）和 prisma generate，并重启后端。</p>
  </div>
  <div class="card g">
    <h4>Windows 与配置</h4>
    <p>Windows 下执行 prisma generate 若提示 .dll 文件被占用（EPERM），先停止正在运行的后端进程再执行。</p>
    <p>修改 server/.env（端口、密钥等）或新增后端模块后需重启后端使配置生效。</p>
  </div>
</div>
</div>

---

<div class="title"><span class="no">6</span>下一步工作</div>
<div class="gist">后续集中在推荐出题、教材联动修改，以及对知识点的总结。</div>

<div class="content">
<div class="vlist fill">
  <div class="card">
    <h4>智能学习模块完善</h4>
    <p>增加推荐出题能力。</p>
  </div>
  <div class="card p">
    <h4>教材管理灵活</h4>
    <p>支持联动修改知识点框架和详情。</p>
  </div>
  <div class="card g">
    <h4>知识点总结</h4>
    <p>增加对知识点的总结能力。</p>
  </div>
</div>
</div>
