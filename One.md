# 暗色遥测剧场 · 交互设计指南

> 基于对 `https://one.stormzhang.com/` 的实际页面、CSS 与交互脚本拆解整理，目标是把这套风格复用到你自己的产品官网上。
> 分析日期：2026-12-31。文中给出的色值、缓动、尺寸与交互规则均来自该站的实现，可直接作为设计 Token 使用。

---

## 0. 一句话定位

**「深空暗底 + 精密仪表读数 + 可上手的产品模拟器 + 分幕电影式滚动」**——把官网做成一台正在运行的设备，而不是一张宣传海报。

它不是常见的 SaaS 落地页（大标题 + 三个卡片 + 客户 logo 墙），而是面向开发者 / 工具型产品的**「剧场式产品演示」**：用户第一眼看到的不是文案，而是一个能点、能切、能看的真实界面；往下滚动像在拆一台机器，每一幕只讲一件事。

**适合**：开发工具、CLI/桌面应用、AI Agent、硬件/引擎类、强调「性能与工程质感」的产品。
**不适合**：电商、内容社区、需要快速扫读大量信息的后台型产品——分幕吸附和高密度遥测会拖慢转化。

---

## 1. 视觉系统

### 1.1 色板（默认 `void` 主题）

| 角色 | Token | 值 | 用途 |
|---|---|---|---|
| 深空底 | `--bg-void` | `#04060D` | 页面底色，近黑带蓝 |
| 抬升层 | `--bg-elev` | `#070B16` | 次级容器 |
| 核心面 | `--surface-core` | `#0A0F1F` | 卡片 / 窗口内底 |
| 高起面 | `--surface-raised` | `#101830` | 浮层、抽屉 |
| 主文字 | `--text-primary` | `#F2F7FB` | 标题、关键数值 |
| 铂金白 | `--text-platinum` | `#EEF3FA` | 主 CTA 底色 |
| 次文字 | `--text-secondary` | `#9BB0CC` | 正文、导航项 |
| 弱文字 | `--text-muted` | `#5F728F` | 单位、注释、刻度 |
| 主强调 | `--accent` | `#6FA3E0` | 光晕、描边、进度 |
| 亮强调 | `--accent-bright` | `#B8D8FF` | 强调文字、标签 |
| 状态色 | `--mint` / `--amber` / `--coral` / `--violet` / `--peach` | `#7EE2B8` / `#F4C06F` / `#E88B84` / `#C084FC` / `#F5C29B` | 配额、成本、告警、模型区分 |

**语义色配套写法**：每个强调色同时提供 `--xxx-rgb` 三元组（如 `--accent-rgb: 111, 163, 224`），用于 `rgba(var(--accent-rgb), .12)` 这类低透明度光晕与描边。换主题时只改一组变量，所有光效自动跟随。

**多主题机制**：站点默认提供 8 套暗色主题（`void` / `mocha` / `tokyo-night` / `dracula` / `nord` / `gruvbox-dark` / `rose-pine` / `kanagawa-wave`），通过 `<html data-theme="...">` 切换，背景色带 `.65s` 过渡。产品文案中宣传 16 套（8 暗 + 8 浅）。你不必做这么多，但**至少保留 `data-theme` 这一层抽象**，方便后续扩展。

### 1.2 字体与字阶

- **展示字体**：`Space Grotesk` → `Outfit` → `PingFang SC` / `Noto Sans SC`
- **正文**：`Outfit` → `PingFang SC` / `Microsoft YaHei`
- **等宽（关键）**：`JetBrains Mono` → `SF Mono` / `Menlo`

等宽字体不是装饰，它承担了**遥测标签、快捷键、版本号、指标读数、eyebrow** 的全部排版，是「精密感」的主要来源。

| 层级 | 规格 | 示例 |
|---|---|---|
| 巨幕宣言 | `clamp(56px, 9.2vw, 134px)` / 700 / `letter-spacing: -.048em` / `line-height: .95` | 快至本能。原生到底。 |
| 分幕标题 | `clamp(34px, 4.6vw, 64px)` / 600 / `-.03em` | 原生 GPU 直绘交互壳 |
| 卡片标题 | `20px ~ 24px` / 600 / `-.02em` | 每一节细节卡 |
| 正文 | `14px ~ 16px` / `line-height: 1.55` | 描述文本 |
| Eyebrow | `11px` mono / `letter-spacing: .28em` / uppercase / 两侧渐隐发丝线 | `01 / 05 · 纯渲染光学界面层` |
| 微刻度 | `9px ~ 11.5px` mono / `letter-spacing: .1em ~ .22em` | `CPU 16% · MEM 16.4G` |

规则：**大字号收紧字距（负 em），小字号放开字距（正 em）**，形成「宏观厚重、微观精密」的对比。

### 1.3 材质与表面

- **发丝描边**：`--border-hairline: rgba(238,243,250,.088)`，强描边 `.18`。尽量不用实色粗边框。
- **圆角层级**：外壳 `26px`、内容核 `20px`、胶囊 `999px`、内部小件 `4~12px`。外圆内方，设备感来自「大圆角外壳 + 小圆角仪表」。
- **毛玻璃导航岛**：`height: 54px`，`background: #050914b8`，`backdrop-filter: blur(22px) saturate(165%)`，`border: 1px solid rgba(238,243,250,.13)`，`inset 0 1px #ffffff26` 内高光 + `0 22px 54px -16px #000000d9` 深投影。
- **光标跟随高光**：容器写入 `--mx` / `--my`，`:before` 用 `radial-gradient(400px circle at var(--mx, 50%) var(--my, 0%), rgba(var(--accent-rgb), .25), transparent 64%)`，hover 时淡入。
- **四角准星**：`.reticle` 11×11px 十字线放在卡片四角，opacity `.48`，工程图纸感。
- **环境层（固定全屏，pointer-events: none）**：
  1. `.ambient-sky` — 顶部与两侧多组径向渐变
  2. `.blueprint-grid` — `68px × 68px` 网格线，`opacity: .2`，用 `radial-gradient` mask 从中心向外淡出
  3. `#global-warp-canvas` — 全屏 Canvas 粒子 /  warp 场
  4. `.grain-layer` — 96px 平铺噪点 PNG，`opacity: .032`
  5. `#fx-canvas` — 冲击波 / 闪光特效层
  6. `.cursor-halo` — 跟随光标的光环

> 这六层是「氛围」而非「内容」，必须全部 `pointer-events: none`，且随主题色联动。

---

## 2. 页面叙事结构（五幕 + 尾声）

导航右侧的游标尺把整页定义为 5 个 Act，每幕承担一个明确任务：

| Act | 锚点 | 内容 | 滚动形态 |
|---|---|---|---|
| 01 Cockpit | `#top` | 品牌开场动画 → **可交互工作台模拟器** | `100dvh` 全屏 |
| 02 Engine | `#engine` | 巨幕性能宣言（如「快至本能。原生到底。」）+ 超频触发 | `100dvh` 全屏 |
| 03 Architecture | `#exploded` | 分层架构拆解，滚动驱动 5 步切换 | sticky 轨道 `290vh` |
| 04 Details | `#gallery` | **无限循环细节画廊**（每卡一个微交互演示） | `100dvh` |
| 05 Download | `#download` | OS 自动识别 + 下载卡片 + 版本信息 | `min-height: calc(100dvh - 92px)` |
| — | `#faq` | 手风琴 FAQ + 页脚 | 常规流式 |

**设计原则**：每屏只讲一个主张；`100dvh` 锁定视口，让滚动变成「翻页/换幕」，而不是无限流淌的长文。

---

## 3. 核心交互模式（本风格的灵魂）

### 3.1 开场品牌序列（Intro → Morph → Workbench）

- 进入页面先播放一段约 1.5–2s 的品牌动画： vortex 双环 → 光核闪白 → 三块 Logo 拼合 → 逐字解码显影标语（`decoding` 态切等宽字体并染色，`locked` 态收敛为白色）→ 扫光掠过。
- 动画结束后 `.hero-intro` 以 `opacity: 0; transform: scale(1.14)` 退场，工作台以 `translate3d(0,44px,0) scale(.968) blur(5px)` 浮现，导航岛和游标尺才出现（`data-nav-visible="1"`）。
- **点击品牌单元可重播开场**；按空格可提前跳过进入工作台。
- 关键实现：用 `<body data-hero-phase="intro|morphing|workbench">` 做状态机，所有过渡由 CSS 驱动、JS 只切换状态。

### 3.2 首屏「可操作模拟器」而非静态截图

这是最值得借鉴的一点：首屏主视觉是一台**完全可点击的桌面应用窗口**（macOS 红黄绿三点、标题栏、侧栏、顶栏遥测、终端流、抽屉），而用户点进去的每一个控件都有真实反馈：

- 侧栏折叠 / 沉浸模式 / Compact Dock 切换
- 项目 Files & Diff 抽屉（⌘O）
- Dashboard 遥测视图：周期切换（今天/昨天/7天/30天/1年）、指标切换（Tokens/成本/会话）、维度切换（Agent/模型/项目）、刷新
- Prompt 历史面板（悬停填回或复制）、极坐标快启轮盘、会话切换
- 顶栏实时遥测：5h / 7d 配额环形进度、Token、成本、t/s、CPU/MEM 迷你折线

**自动演示 + 手动接管**：无操作时按固定序列自动轮播，每个状态停留 4.4–6.6 秒（radial 5200 → handoff 6600 → dashboard 6200 → prompts 5000 → dock 4400 → immersive 5200 ms）；一旦用户点击/交互，立刻停止自动轮播、交由用户控制，离屏后恢复。

> 迁移到你的网站：不必做这么复杂，但务必让首屏主视觉**至少包含 3 个可切换状态**（如视图切换、参数切换、抽屉开合）。「能点」比「好看」更能建立产品信任。

### 3.3 分幕吸附滚动

- 桌面端（`>768px` 且非 `prefers-reduced-motion`）对带 `data-act-snap` 的幕做滚轮吸附：一次滚轮 → 一幕，带 1.2s 冷却防止连跳。
- 主动放行条件：`e.ctrlKey`（缩放）、`e.shiftKey`、横向滚动 `|deltaX| > |deltaY| * 0.85`、正在拖拽、URL hash 直达后的 1.8s 缓冲期。
- 移动端完全关闭吸附，回归原生滚动。

### 3.4 离屏暂停（性能纪律）

- `IntersectionObserver` 监测每个 section，离开视口即加 `.is-offscreen`；CSS 全局规则 `.is-offscreen, .is-offscreen * { animation-play-state: paused !important }`，同时暂停对应 Canvas 绘制与自动演示计时器。
- 下方样式表用 `media="print"` + `data-href` 延后加载，进入视口前切换 `media="all"`。
- 大段使用 `content-visibility: auto` + `contain-intrinsic-block-size`。

### 3.5 无限循环细节画廊

第 4 幕把 14 张「细节卡」做成一个可无缝循环的横向轨道：

1. 克隆整组卡片追加到轨道末尾，用 `offsetLeft` 差值算出单周期宽度 `C`，位移统一取模 `q(x)`。
2. **拖拽惯性**：`pointerdown/move/up` + `setPointerCapture`，速度限幅 ±64，松手后衰减滑动。
3. **滚轮横向**：`wheel` 中 `|deltaX| > |deltaY|*.85` 或 `Shift + 滚轮` 时 `preventDefault()` 并横向推进 `1.18` 倍。
4. **边缘感应**：指针进入视口左右各 19% 区域时自动缓速推进（不抢焦点，触屏不启用）。
5. **键盘 / 圆点**：`←` `→` 切换最近卡片，底部 tick-dots 直达。
6. 每张卡内部还有独立微交互（如按键连按、端口拦截、CAS 冲突、双窗迁移），卡片的动效与整页动效互不干扰。

### 3.6 指针与导航微交互

| 组件 | 行为 |
|---|---|
| 光标光晕 `.cursor-halo` | 默认 32px 跟随；悬停可交互元素 `.hot` 放大到 52px；悬停「超频/高危」元素 `.hyper` 放大到 72px 并转琥珀色 |
| 磁吸 `.magnetic` | `pointermove` 时按 `0.14` 系数偏移，`pointerleave` 归零 |
| 顶部进度光束 | 2px 高，`transform: scaleX(进度)` + 蓝白渐变发光 |
| 右侧游标尺 `.vernier-rail` | `000%` 读数 + 5 个分段点；激活点横条从 14px 拉长到 28px 并发光，标签 hover 时展开；第 4 幕自动淡到 `.24` 避免干扰画廊 |
| 主 CTA | 浅色胶囊 + 深色圆形箭头 orb；hover 时 orb 放大 1.07、箭头下移 1.8px，`:active` 整体缩到 `.975` |
| 冲击波 | 关键点击点生成 `spawnShockwave(x, y, strength)` 扩散环 |

### 3.7 其他实用交互

- **主题 / 语言热切换**：`data-i18n` + 字典对象全站切换文案，无需刷新。
- **OS 自动检测**：从 `navigator.userAgent` 判定 macOS / Windows / Linux，自动选中对应下载卡，同时保留手动切换。
- **快捷键与键盘可达性**：`Space` 跳过开场/触发超频；`Esc` 按层级逐层关闭（浮窗 → 抽屉 → 弹层）；`←/→` 画廊；`↑/↓/Home/End` FAQ 手风琴。
- **Toast 反馈**：复制、切换等操作给出轻量胶囊提示（带呼吸圆点，约 2s 自动消失）。
- **降级与无障碍**：`prefers-reduced-motion: reduce` 时把所有动画压到 `0.01ms`、`reveal` 直接可见；语义化 `<details>` 做 FAQ；Canvas 层均 `aria-hidden="true"`，真实标题放 `.sr-only`。

---

## 4. 动效规范

### 4.1 缓动与时长（直接抄）

```css
--ease-fluid:  cubic-bezier(.22, 1, .36, 1);   /* 主缓动：快出慢收，用于位移/淡入/幕切换 */
--ease-spring: cubic-bezier(.32, .72, 0, 1);   /* 弹性：用于按钮、光环、pip 伸缩 */
```

| 类别 | 时长 | 用途 |
|---|---|---|
| 瞬时反馈 | `.14s ~ .18s` | 闪光、按下态、遥测数字刷新 |
| 微交互 | `.25s ~ .45s` | hover 颜色、描边、光晕、orb |
| 组件过渡 | `.6s ~ 1.05s` | 抽屉、导航显隐、卡片入场 |
| 品牌/幕切换 | `1.1s ~ 1.2s` | 开场退场、工作台浮现 |
| 自动演示停留 | `4.4s ~ 6.6s` | 模拟器轮播每个状态 |

### 4.2 招牌动效清单

- **逐字解码**：标语每个字符先以等宽 + 彩色 + `blur(8px)` + `translateY(10px)` 闪现，再收敛为白色锁定态，末尾句点用强调色点亮。
- **色差分离（Chromatic Aberration）**：巨幕标题 hover / 超频态下，`:before` 青色左移 4px、`:after` 琥珀右移 4px，`mix-blend-mode: screen`。
- **扫光 / 高光掠过**：`mask-image: linear-gradient(90deg, transparent, #000 18%, #000 82%, transparent)` 内做径向扫光位移。
- **呼吸光点**：`pulse-breathe` 2.2s，`scale(1) → scale(1.4)`。
- **滚动引导线**：1px 竖线内白色光点每 2.2s 自上而下滴落。

---

## 5. 文案与信息风格

这套视觉只有在配套文案下才成立，两者是一体的：

1. **中英混排、术语前置**：`RUST + GPUI`、`ZERO-WRAPPER 10-AGENT MATRIX`、`L1 终端态 / L2 原生日志 / L3 <5ms Hook`。英文大写等宽作「铭牌」，中文作「解释」。
2. **数字必须精确且带单位**：`120 Hz`、`< 400 ms`、`0 网页套壳`、`0.00 px 横向偏移`、`P99 6.5 ms`。避免「极快」「很稳」。
3. **快捷键直接印在 UI 上**：`⌘M`、`⌘O`、`⌘.`、`Esc 中断`、`Ctrl+C ×2`。让界面看起来是真实工具而非示意图。
4. **细节叙事用「问题 → 解法 → 证据」三段式**：例如「被挡住，就彻底停帧」→「全遮挡自动零帧休眠」→「24fps 锁定全遮挡测试」。
5. **克制的价值主张**：章节标题偏向人事/物理隐喻（「于无声处，见真功夫」「底层会呼吸，代码永锐利」），具体信息交给下方读数。

---

## 6. 最小可复用代码骨架

把下面三段放进任意项目即可获得 70% 的风格辨识度。

### 6.1 Design Tokens

```css
:root {
  --bg-void: #04060D;
  --bg-elev: #070B16;
  --surface-core: #0A0F1F;
  --surface-raised: #101830;
  --text-primary: #F2F7FB;
  --text-secondary: #9BB0CC;
  --text-muted: #5F728F;
  --accent: #6FA3E0;
  --accent-rgb: 111, 163, 224;
  --accent-bright: #B8D8FF;
  --mint: #7EE2B8;
  --amber: #F4C06F;
  --border-hairline: rgba(238, 243, 250, .088);
  --border-strong: rgba(238, 243, 250, .18);
  --radius-shell: 26px;
  --radius-core: 20px;
  --radius-pill: 999px;
  --ease-fluid: cubic-bezier(.22, 1, .36, 1);
  --ease-spring: cubic-bezier(.32, .72, 0, 1);
  --font-display: "Space Grotesk", "Outfit", "PingFang SC", "Noto Sans SC", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, "SF Mono", Menlo, monospace;
}

/* 氛围层 */
.ambient-sky {
  position: fixed; inset: 0; z-index: 0; pointer-events: none;
  background:
    radial-gradient(70% 56% at 50% -14%, rgba(var(--accent-rgb), .22), transparent 72%),
    radial-gradient(38% 36% at 88% 24%, rgba(var(--accent-rgb), .09), transparent 70%);
}
.blueprint-grid {
  position: fixed; inset: 0; z-index: 0; pointer-events: none; opacity: .2;
  background-image:
    linear-gradient(to right, rgba(238, 243, 250, .028) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(238, 243, 250, .028) 1px, transparent 1px);
  background-size: 68px 68px;
  mask-image: radial-gradient(ellipse 90% 84% at 50% 45%, #000 18%, transparent 88%);
}

/* 导航胶囊 */
.nav-island {
  position: fixed; top: 14px; left: 50%; transform: translateX(-50%);
  z-index: 75; height: 54px; padding: 5px 6px 5px 20px;
  display: flex; align-items: center; gap: 16px;
  border-radius: var(--radius-pill);
  background: #050914b8;
  backdrop-filter: blur(22px) saturate(165%);
  border: 1px solid rgba(238, 243, 250, .13);
  box-shadow: inset 0 1px #ffffff26, 0 22px 54px -16px #000000d9;
}

/* 主 CTA */
.cta-primary {
  display: inline-flex; align-items: center; gap: 12px;
  padding: 5px 5px 5px 22px; border-radius: var(--radius-pill);
  background: var(--text-primary); color: #050812;
  font-weight: 600; font-size: 14.5px;
  box-shadow: 0 0 0 1px #ffffff73 inset, 0 14px 36px -10px rgba(var(--accent-rgb), .65);
  transition: transform .45s var(--ease-spring), box-shadow .45s;
}
.cta-primary:active { transform: scale(.975); }
.cta-orb {
  width: 36px; height: 36px; border-radius: 50%;
  background: #070d1d; color: var(--accent-bright);
  display: inline-flex; align-items: center; justify-content: center;
  transition: transform .45s var(--ease-spring);
}
.cta-primary:hover .cta-orb { transform: scale(1.07); }

/* 卡片跟随高光 + 离屏暂停 */
.bezel { position: relative; padding: 6px; border-radius: var(--radius-shell);
  background: linear-gradient(180deg, #eef3fa1c, #eef3fa07);
  border: 1px solid var(--border-hairline);
  box-shadow: inset 0 1px #ffffff29, 0 36px 84px -28px #000000eb; }
.bezel::before {
  content: ""; position: absolute; inset: 0; border-radius: inherit; pointer-events: none;
  background: radial-gradient(400px circle at var(--mx, 50%) var(--my, 0%),
              rgba(var(--accent-rgb), .25), transparent 64%);
  opacity: 0; transition: opacity .45s var(--ease-fluid);
}
.bezel:hover::before { opacity: 1; }
.is-offscreen, .is-offscreen *, .is-offscreen *::before, .is-offscreen *::after {
  animation-play-state: paused !important;
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .01ms !important; transition-duration: .01ms !important; }
}
```

### 6.2 滚动进度 + 磁吸 + 光标光晕 + 离屏暂停

```js
const halo = document.querySelector('.cursor-halo');
let hx = -100, hy = -100, cx = -100, cy = -100;

window.addEventListener('pointermove', (e) => {
  hx = e.clientX; hy = e.clientY;
  halo?.classList.add('visible');
  halo?.classList.toggle('hot', !!e.target.closest('a, button, [data-hot]'));
  halo?.classList.toggle('hyper', !!e.target.closest('[data-hyper]'));
});

function raf() {
  cx += (hx - cx) * .22; cy += (hy - cy) * .22;
  if (halo) halo.style.transform = `translate3d(${cx - 16}px, ${cy - 16}px, 0)`;
  requestAnimationFrame(raf);
}
raf();

// 磁吸（系数 0.14）
document.querySelectorAll('.magnetic').forEach((el) => {
  el.addEventListener('pointermove', (e) => {
    const r = el.getBoundingClientRect();
    el.style.transform = `translate3d(${((e.clientX - r.left - r.width / 2) * .14).toFixed(1)}px,
                                     ${((e.clientY - r.top - r.height / 2) * .22).toFixed(1)}px, 0)`;
  });
  el.addEventListener('pointerleave', () => { el.style.transform = 'translate3d(0,0,0)'; });
});

// 顶部进度光束
const beam = document.querySelector('.scroll-beam-fill');
addEventListener('scroll', () => {
  const p = scrollY / Math.max(1, document.documentElement.scrollHeight - innerHeight);
  if (beam) beam.style.transform = `scaleX(${p})`;
}, { passive: true });

// 离屏暂停
const io = new IntersectionObserver((entries) => {
  entries.forEach((en) => en.target.classList.toggle('is-offscreen', !en.isIntersecting));
}, { threshold: 0.001 });
document.querySelectorAll('section').forEach((s) => io.observe(s));

// 入场 reveal（只触发一次）
const rev = new IntersectionObserver((entries) => {
  entries.forEach((en) => { if (en.isIntersecting) { en.target.classList.add('in'); rev.unobserve(en.target); } });
}, { threshold: .12 });
document.querySelectorAll('.reveal').forEach((el) => rev.observe(el));
```

### 6.3 无限循环横向轨道（简化版）

```js
// <div class="viewport"><div class="track">…cards…</div></div>
const track = document.querySelector('.track');
const originals = Array.from(track.children);
originals.forEach((node) => {
  const clone = node.cloneNode(true);
  clone.setAttribute('aria-hidden', 'true');
  track.appendChild(clone);
});
let offset = 0, down = false, startX = 0, startOffset = 0;
const mod = (x, c) => ((x % c) + c) % c;
const cycle = () => originals.reduce((w, el) => w + el.offsetWidth + 24, 0);

track.parentElement.addEventListener('pointerdown', (e) => {
  down = true; startX = e.clientX; startOffset = offset;
});
addEventListener('pointermove', (e) => {
  if (down) offset = mod(startOffset + (e.clientX - startX), cycle());
});
addEventListener('pointerup', () => { down = false; });
```

---

## 7. 落地建议与避坑

**分阶段实施**（不要一次全做）：

1. **第一阶段 · 骨架**：Token + 氛围层 + 导航胶囊 + 分幕布局 + 光标跟随高光。这一步就能拿到 60% 气质。
2. **第二阶段 · 主角**：把首屏静态图换成至少 3 态可交互的模拟器，加自动轮播 + 手动接管。
3. **第三阶段 · 节奏**：入场动画、进度光束、游标尺、无限画廊、离屏暂停。
4. **第四阶段 · 精修**：键盘导航、主题/语言切换、OS 检测、精确遥测文案。

**必须避开的坑**：

- **别让动效遮住内容**：原站明确写着「节律极光只作底层陪伴，显式代码与高亮块恒定保持实底清晰」。所有光效都在内容之下，正文容器保持实底高对比。
- **性能优先于炫技**：固定全屏 Canvas 数量控制在 2–3 个以内，离屏即停，移动端直接关闭重特效；`prefers-reduced-motion` 一定要做。
- **吸附滚动要留逃生口**：一旦劫持滚轮，用户想自由停留就会烦躁。务必在横向滚动、Shift、触屏、锚点跳转时放行。
- **移动端做减法**：隐藏游标尺和光标光晕、关闭吸附、隐藏导航中间链接、缩小巨幕字号。原站在 `≤1140px` 隐藏光晕与游标尺，在 `≤768px` 隐藏导航链接与顶部光幕。
- **信息密度要配得上视觉密度**：这套风格靠「真实数字、真实快捷键、真实路径」撑起可信度；如果内容全是空泛形容词，会显得像套了壳的demo。

---

## 8. 一句话检查清单

- [ ] 深色底不是纯黑，带蓝色倾向，且有径向氛围光 + 淡网格 + 极轻噪点
- [ ] 等宽字体承担所有标签、数值、快捷键
- [ ] 首屏是可点击的产品模拟器，不是静态截图
- [ ] 每幕 `100dvh`，一次只讲一个主张
- [ ] 缓动统一用 `cubic-bezier(.22,1,.36,1)` 与 `cubic-bezier(.32,.72,0,1)`
- [ ] 所有光效 `pointer-events: none`，正文恒定实底高对比
- [ ] 离屏暂停 + reduced-motion + 移动端降级齐备
- [ ] 文案里有精确数字、真实路径和快捷键
