# IksmHub Marp / HTML 胶片规范（2026-12-19）

> 内容取舍与叙事标准见仓库根目录 [SLIDE-STANDARD.md](../SLIDE-STANDARD.md)。本文件只保留视觉与导出细则。

从现有 `marp/*/slides.md`（PIS/AOS/DMP 等）归纳。生成新 slide 必须遵守。

## 1. Front-matter（强制）

```yaml
---
marp: true
theme: default
paginate: true
html: true
size: 16:9
iksm-source: iksm/<NN>-<Project>/<XXX>_intro.md
version: vX.Y.Z
---
```

- `theme: default` + 文内 `<style>` 覆盖，形成统一「深蓝科技」风格；不要换 Marp 内置其它主题名。
- 新版本必须新建 `marp/<ID>/vX.Y.Z/`，禁止覆盖旧版。
- 导出：`marp marp/<ID>/vX.Y.Z/slides.md -o output/<ID>/vX.Y.Z/slides.html --html`；禁止手改 `output/`。

## 2. 主题风格（视觉）

| 项 | 值 |
| --- | --- |
| 背景 | `#0b1020`（封面用动感渐变 `#070b18 → #101a3d → #1a0f38`） |
| 正文色 | `#e8ecf8` |
| 页码色 | `#5a6490` |
| 字体 | `"Microsoft YaHei", "PingFang SC", "Segoe UI", sans-serif` |
| 基准字号 | `20px`，左对齐，`padding: 0` |
| 强调青 | `#00e5ff` / `#7fe9ff` |
| 紫 | `#c792ff` / `#7c4dff` |
| 绿 | `#69f0ae` |
| 橙 | `#ffb020` |
| 红 | `#ff5470` |
| 题眼灰 | `#8b96b8` |
| 注释灰 | `#6b7594`，加粗提示用 `#9fb4ff` |

封面：网格背景 + 三色光晕 orb + 超大渐变标题字 + 右下角淡色编号。

## 3. 页面骨架（题眼 / 标题 / 注释）

每页（非封面）固定三层：

1. **标题** `.title`：左上；编号用 `<span class="no">`（青色），章页写 intro 的 `X`，小节页写 `x.x`；标题文字用 intro 原名。左侧竖条渐变青→紫。
2. **题眼** `.gist`：标题下 2～3 行概括；关键词用 `<em>`（默认青），语义色：`.p` 紫、`.g` 绿、`.o` 橙、`.r` 红。
3. **内容** `.content`：`margin: 156px 64px 78px; height: 486px`。
4. **注释** `.note`：底栏细线上方；`<b>要点：</b>` 后只跟与系统相关、且能在 intro 找到依据的一句边界。

只有截图、没有并排短文时，用 `<!-- _class: shot -->`：内容区抬高、图居中；界面截图加 `class="ui"`（圆角+青边+阴影）。

同一小节既有配图又有短文时，用 `.media-split`：左图约 70%，右文约 30%。图片顶边与文字顶边对齐。文字较长时分页，不硬塞进右栏。

```html
<div class="content">
  <div class="media-split">
    <div class="media"><img class="ui" src="assets/example.png" alt="界面" /></div>
    <div class="copy"><div class="card"><h4>要点</h4><p>短说明。</p></div></div>
  </div>
</div>
```

```css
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
```

## 4. 版式组件

- **卡片** `.card`：半透明底+细边；悬停上浮。色变体：`.p` / `.g` / `.o` / `.r` 改 `h4` 色；紧凑用 `.slim`。
- **左右栏** `.cols` > `.col-l`（flex 6）+ `.col-r`（flex 3.5）。
- **等分** `.grid`（可 `.wrap`）；纵向 `.vlist`。
- **标签** `.chips` > `.chip`（及 `.p/.g/.o/.r`）。
- **列表** `ul.tight`；`li b` 用青色强调。
- **架构条** `.stack` 纵向叠卡片。
- **Q&A** `details.qa`（可点击展开）。
- **表格**：少用原生 Markdown 表；优先卡片网格。若必须用表，放在 `.content` 内，表头青字、行间半透明分隔，避免白底大表破坏暗色主题。

## 5. 内容与动画

- `.content` 直接子元素依次 `fadeUp`（每项 delay +0.1s）。
- 一页一事：题眼说清「这一页只讲什么」；细节进卡片/列表，不堆长文。
- 整页截图：题眼极短 + 大图；说明进 `.note`。
- 图文同页：左图右文，顶边对齐；右栏用卡片写短说明。
- 页脚 `.note` 仅写与系统相关的一句边界（须能在 intro 找到依据）；版本与溯源写在 Git 提交与 catalog，不写在胶片上（见 SLIDE-STANDARD.md）。

## 6. HTML 导出要求

- 仅用 Marp CLI 从对应版本 `slides.md` 导出；`output` 与 `marp` 同 ID、同版本号。
- 资源：`marp/.../assets/` 与导出后 `output/.../assets/` 对齐；iksm 侧图片通常在 `iksm/.../files/`，slide 内引用 `assets/`（生成时复制）。
- 站点清单：更新 `hub/catalog.json`（documents.html / version / exports）与必要时 `hub/shelf-config.json`。
- 提交前缀：`iksm:` / `marp(<ID>):` / `output(<ID>):` / `docs:`。

## 7. intro → slide 工作流

1. 同步 `mydoc/XXX_intro.md` + 引用图 → `iksm/<NN>-.../`。
2. 对照旧版 slide，按语义增量：内容扩充 → 次版本；文案/样式 → 修订号；结构大改 → 主版本。
3. 复制上一版目录为新 `vX.Y.Z`，改 front-matter `version`，重写/增补页，复制更新 assets。
4. 导出 HTML，更新 catalog，分提交推送。
