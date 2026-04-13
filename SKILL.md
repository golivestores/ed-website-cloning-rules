---
name: ed-website-cloning-rules
description: "Best practices for recreating, cloning, or building websites from visual references. Use when the user wants to clone a website, recreate a site from screenshots or URLs, build a page that looks like an existing site, or replicate a design they've seen. Trigger when the user says things like 'make it look like this site', 'clone this website', 'recreate this page', provides a URL or screenshot to replicate, or wants to build a static site from visual reference. Also trigger for Chinese requests like 仿站, 克隆网站, 照着这个网站做, 复刻页面, 参考这个设计. This is for website recreation from visual references — NOT for building from scratch with no reference (use frontend-design or tob/toc-website-standards instead)."
---

# Website Recreation / Cloning Best Practices

## Principle 0: 1:1 还原 = 看代码写代码，绝不猜测（最高优先级）

**核心目标是视觉与交互的 1:1 还原。** 这条原则高于所有其他规则。

### 实现流程（铁律，无例外）

```
看原站代码（JS/CSS） → 写跟原站一样的代码 → 用户通过 console 对比排查 → 直至效果一致
```

### 禁止猜测的内容

| 禁止猜测 | 必须从原站提取 |
|---------|--------------|
| 动画参数（duration, ease, delay, stagger） | prettify 原站 JS → 搜索 gsap/anime/framer 调用 → 逐字提取参数 |
| CSS 值（颜色、间距、字号、行高） | 从原站编译后的 CSS 中 grep 提取精确值 |
| 旋转速度、方向 | 从 CSS `--animate-*` 变量或 `@keyframes` 提取 |
| 滚动触发范围（start/end） | 从 JS 中的 `scrollTrigger` 配置提取 |
| 自定义 utility class 定义 | 从 CSS 中搜索 `.className{...}` 提取完整定义 |
| 全局 reset 或 base 样式 | 不要自己加 `* { margin: 0; padding: 0 }`，看原站是否有 |
| Minified 常量/枚举值（toneMapping, colorSpace 等） | 顺着引用链追到具体数值：`EoG → return o → o = 1 → LinearToneMapping`。**花 2 分钟追代码查证，比花 20 分钟调试错误的假设快得多。** |
| HTML 属性（width, height, loading 等） | curl HTML 里有什么就写什么，**一个属性都不要自己加**——HTML 属性会覆盖 CSS 规则 |

### 当代码中找不到答案时

不要猜。让用户通过 console 在原站提取运行时值：

```js
// 提取元素的计算样式
let el = document.querySelector('.target');
let s = getComputedStyle(el);
console.log('fontSize:', s.fontSize, 'padding:', s.padding, 'color:', s.color);

// 提取 GSAP 运行时状态
let el = document.querySelector('.animated-element');
console.log('style:', el.style.cssText);
```

然后在我们的站运行同样的命令，**对比两组数据**定位差异。

### Console 对比排查流程（标准调试方法）

```
1. 在原站 console 运行检查命令 → 记录输出
2. 在我们站 console 运行同样命令 → 记录输出
3. 对比两组输出 → 找到具体差异值
4. 从原站代码中找到产生该值的代码
5. 在我们的代码中写入相同逻辑
6. 重复直至输出一致
```

---

## Core Principles

1. **Extract > Guess > Imitate.** What you see may not be how it's built. Source code is the only truth.
2. **CSS files ≠ runtime implementation.** CSS may reference SVG feTurbulence, but JS may use Canvas 2D. Always verify from runtime code.
3. **Copy original first, optimize later (if ever).** Use the original's exact class names, HTML structure, and parameters. Don't invent your own — it creates rework. Make it work, THEN decide if cleanup is needed (usually it isn't).
4. **JS interaction code: verbatim copy, not rewrite.** When L3 source is available, copy the original JS **character-for-character** with only the minimum necessary changes (e.g., replacing Webpack `require()` with CDN `<script>` tags). **Never "understand the intent then rewrite"** — rewriting inevitably introduces micro-differences (wrong IIFE arguments, wrong timing values, wrong string delimiters, wrong conditional branches) that each produce a visible bug. If the original writes `}()`, you write `}()` — not `}(0)`. If the original uses `/n` as a text separator, you use `/n` — not `\n`.
5. **Never strip framework scoping markers (data-v-*, data-astro-*, ng-* etc.).** Even when rebuilding as plain HTML/CSS/JS, **keep** the original's CSS scoping attributes in both HTML and CSS. Vue uses `[data-v-xxxxxx]`, Astro uses `[data-astro-*]`, Angular uses `[_ngcontent-*]`. These prevent generic class names (`.container`, `.content`, `.title`, `.block`, `.background`) from colliding across sections. Removing them causes **every section's styles to bleed into every other section**, producing layout chaos that's extremely hard to debug. The only things you should modify in the CSS are asset paths (fonts, images). Leave all selector structure intact.

---

## Phase 0: Reconnaissance (before writing any code, ~30 min)

### Step 1: Source Code Acquisition — curl-first, fallback to manual

**核心原则：所有资源（HTML、CSS、JS、图片、字体）优先通过 curl/WebFetch 直接抓取。只有在抓取失败时，才要求用户手动操作。**

#### Step 1a: HTML 源码获取（最重要）

```bash
# 第一步永远是 curl 抓取原始 HTML
curl -s "https://target-site.com" -o /tmp/target-source.html
```

**为什么不能用浏览器 "Save As"：** 浏览器保存的是 JS 执行完毕后的 DOM，包含三类污染：
1. **GSAP/动画库的内联 style** — `style="transform: translate(0%, -30%); opacity: 0"` 等运行时状态被固化，页面重新加载后与 JS 动画冲突
2. **SplitText 等文本拆分结果** — `"Book the Flight"` 变成 13 个 `<div>B</div><div>o</div>...`，JS 再次执行时双重拆分导致动画失效
3. **DOM 闭合标签错乱** — 大型单行 HTML（>1MB）在保存过程中 `</div>` 被多写或少写，破坏嵌套结构，导致 CSS 布局（sticky、flex）全部失效

**curl 拿到的是服务器返回的原始 HTML** — JS 还没执行，没有上述任何污染。

| 尝试顺序 | 方法 | 成功标志 |
|----------|------|---------|
| 1 | `curl -s "URL" -o /tmp/source.html` | 返回 `<!DOCTYPE html>` 开头的完整 HTML |
| 2 | `curl -s -L "URL"` (跟随重定向) | 同上 |
| 3 | `curl -s -H "User-Agent: Mozilla/5.0..." "URL"` (模拟浏览器 UA) | 同上 |
| 4（失败才用） | 告知用户：curl 无法获取此页面（可能是 SPA、需要登录、或有 bot 检测），请用浏览器打开页面 → 右键 → 查看页面源代码 → 全选复制 → 保存为 `.html` 文件 | 用户提供文件 |

> **⚠️ 注意**：即使用户已经提供了浏览器保存的 HTML，仍然必须先 curl 原站获取干净 HTML 作为**基础文件**。用户提供的浏览器 HTML 只能作为"JS 渲染内容的参考"（查看 JS 动态注入了哪些元素），**绝不能直接作为项目的 HTML 文件使用**。

#### Step 1b: CSS / JS / 资源文件获取

从 Step 1a 拿到的 HTML 中解析所有资源 URL，逐一 curl 抓取：

```bash
# 从 HTML 中提取 CSS/JS URL
grep -oE '(src|href)="[^"]*\.(css|js)"' /tmp/source.html

# 逐一下载
curl -sI "https://cdn.example.com/style.css"  # 先检查是否可访问
curl -s "https://cdn.example.com/style.css" -o /tmp/style.css  # 可以就下载
```

| 尝试顺序 | 方法 | 何时用 |
|----------|------|--------|
| 1 | `curl -sI "URL"` 检查状态码 → `curl -s "URL" -o file` 下载 | 所有资源的默认方式 |
| 2 | 加 `Referer` 头：`curl -s -H "Referer: https://target-site.com" "URL"` | 返回 403 时 |
| 3（失败才用） | 告知用户：`[具体URL]` 返回 403/需要认证，请从 DevTools → Network → 右键该文件 → Save as 保存 | curl 所有方式都失败 |

**告知用户的格式**（当 curl 失败时）：
> ❌ 以下资源无法通过 curl 获取（返回 403）：
> - `https://cdn.example.com/xxx.js` — 请在 DevTools Network 面板中找到此文件，右键 → Save as
> - `https://fonts.example.com/font.woff2` — 同上
>
> 其余 12 个资源已全部自动获取成功。

#### Step 1c: JS Chunk Prettify（动画参数提取的前提）

下载 JS chunk 后，**立即 prettify** 以便后续搜索动画参数：

```bash
# 下载并 prettify 所有 JS chunk
for chunk in /tmp/project_*.js; do
  npx -y prettier --parser babel "$chunk" > "${chunk%.js}_pretty.js" 2>/dev/null
done

# 搜索动画库使用
grep -l "gsap\|ScrollTrigger\|SplitText\|Lenis\|anime\|framer" /tmp/project_*_pretty.js

# 建立 chunk → 功能映射表
grep -l "herocandy\|hero\|Header\|footer" /tmp/project_*_pretty.js
```

**必须在写任何动画代码之前完成 prettify + 搜索。** 否则会陷入"猜参数→效果不对→调试"的循环。

#### Source Level Hierarchy (参考，非必须逐级尝试)

| Level | Source | 说明 |
|-------|--------|------|
| **L1** | Public GitHub/GitLab repo | 搜索 GitHub 找原始仓库（最理想但少见） |
| **L2** | Source Maps (`.map` files) | 尝试 `xxx.js.map` URL |
| **L3** | curl 抓取的 HTML + CSS + JS | **最常用的方式**，大多数网站都可以 |
| **L4** | 用户手动提供（curl 失败时的后备） | SPA、需要登录、bot 检测等场景 |
| **L5** | 仅截图（最后手段） | 所有代码获取方式都失败 |

### Step 2: DOM Structure Verification

Step 1a 的 curl HTML 就是基础 DOM 结构。但需要检查是否有 JS 动态注入的内容：

1. **对比 curl HTML 与浏览器渲染结果**：curl 的 HTML 可能缺少 JS 动态注入的元素（如 SPA 路由渲染的内容、CMS 动态加载的列表）
2. **如果缺少内容**：让用户在原站打开 Console 运行：
```js
copy(document.querySelector('main')?.innerHTML || document.body.innerHTML)
```
3. **将导出的内容与 curl HTML 对比**，仅补充 curl 中缺失的 JS 渲染部分——**不要用浏览器 DOM 替换 curl HTML**

> **原则：curl HTML 是骨架，浏览器 DOM 只用于补充 JS 渲染内容。** 如果 curl HTML 已经包含所有内容（服务端渲染的网站，如 Webflow、WordPress），则完全不需要浏览器 DOM。

### Step 3: Assets — Download ALL to Local

**来自 Bombon 项目的教训：开发阶段使用原站 URL 看似省事，但会遇到各种问题（Next.js Image 代理 400、CORS、CDN 缓存）。建议一开始就下载所有资源到本地。**

```bash
# 从 HTML 提取所有图片路径，批量下载
grep -oE 'src="[^"]*\.(png|jpg|webp|svg)"' /tmp/source.html | \
  sed 's/src="//;s/"$//' | sort -u | while read path; do
  mkdir -p "public/$(dirname $path)"
  curl -s "https://target-site.com$path" -o "public$path"
done
```

特别注意：
- **Next.js 项目**：Next.js `Image` 组件对外部 URL 可能返回 400，即使配置了 `remotePatterns`。直接下载到 `public/` 最可靠
- **音频文件**：搜索 HTML/JS 中的 `.mp3`/`.wav`/`.ogg` 引用，单独下载
- **字体文件**：从 CSS 的 `@font-face` 中提取 URL 下载
- **CSS background-image**：搜索 `url(...)` 引用

When downloading IS needed, **Claude should try fetching directly first**. Only ask the user to save from DevTools if the fetch fails (403, auth required, CDN redirect issues).

#### Three.js / WebGL / Canvas 站点的资源发现（迭代式）

对于 canvas/WebGL 类站点，静态 `grep` JS 只能发现一小部分资源。**必须使用服务器 404 日志迭代发现资源：**

```
启动本地服务器 → 打开页面 → 查看 404 日志 → 下载缺失资源 → 刷新 → 重复
```

原因：
1. JS 动态拼接路径：`ASSET_DIR + "/models/" + sceneName + "/" + glbName + ".glb"` — grep 找不到完整 URL
2. JSON 嵌套依赖链：JS → `landing.json` → `st.json` → `models/stationery/*.glb`，每轮修复可能触发下一批懒加载
3. JSON 短名 ≠ 服务器目录名：`st.json` → `models/stationery/`，`f.json` → `models/furniture/`，只有 404 日志能揭示真实路径映射

### Step 4: Build Source Mapping Table (L2/L3 only)

After downloading JS chunks to `/tmp/`, search for component keywords:

```bash
grep -l "keyword" /tmp/project_*.js
```

Output a component→file mapping table before extracting any code.

### Step 5: Screenshot Every Section

Desktop (1440px) + mobile (375px) for each section. These are the visual reference for comparison.

### >>> MEMORY CHECKPOINT <<<
Save to memory: tech stack identified, source level achieved (L1-L5), component→file mapping table, key findings from DOM export.

---

## Phase 0.5: 决策门——镜像 vs 重建（必须在写任何代码之前完成）

**Phase 0 完成后，立即做以下判断，决定走镜像还是重建。默认优先镜像——镜像 = 零原创代码 = 1:1 还原 = 最快交付。**

### 判断流程

```
curl HTML 是否包含完整 DOM 内容？（不是空壳 <div id="root"></div>）
├─ YES → 检查 JS/CSS 能否获取？
│   ├─ 直接 curl 200 → ✅ 镜像方案 A（静态服务器）
│   ├─ 403 但加 UA/Referer 后 200 → ✅ 镜像方案 A（静态服务器）
│   ├─ JS 需要透传（React hydration 需要完整 chunk 链） → ✅ 镜像方案 B（反向代理）
│   └─ 所有方式都 403 且用户也无法提供 → ❌ 进入重建流程
└─ NO（SPA 空壳） → ❌ 进入重建流程
```

### 镜像方案 A：curl HTML + 静态服务器（最简单）

**适用条件**：curl HTML 完整 + JS 不做 hydration（Webflow、WordPress、Hugo、纯 HTML 站）

```
project/
├── index.html          ← curl HTML
├── css/style.css       ← curl 或保持 CDN
├── js/main.js          ← curl
└── (images 保持 CDN 引用，CORS 允许即可)
```

启动：`python3 -m http.server 8899` 或 `npx serve .`

### 镜像方案 B：curl HTML + Node.js 反向代理（React/Vue/Nuxt SSR 站）

**适用条件**：curl HTML 完整 + JS 做 hydration（React SSR、Nuxt SSR、SFCC/Mobify 等）

React hydration 是全有或全无——任何 JS chunk 404 就可能清空 DOM。反向代理自动透传所有 JS/CSS/图片请求到原站，**不需要提前发现和下载所有 chunk**。

```
浏览器 → Node.js proxy (localhost:3000) → 原站
              ↓
    本地文件优先：index.html, JS, 字体
    其余透传：图片、视频、API、动态 chunk
```

```javascript
// server.js 核心结构（~50 行）
// 1. "/" → 返回本地 curl HTML
// 2. "/mobify/*" 或 "/_next/*" 等本地已有的 JS/字体 → 返回本地文件
// 3. 其余请求 → https 透传到原站（带 UA + Referer 头）
```

**关键：代理请求时必须设置 UA 和 Referer 头，否则 CDN 可能 403。**

### ⚠️ CSS-in-JS 不等于"需要重建"

**常见错误判断**：看到 `css-xxxxx` 类名（Emotion/Styled-components/Chakra UI）→ 以为"CSS 是客户端动态生成的，curl 拿不到" → 走重建。

**实际情况**：如果站点使用 SSR（服务端渲染），CSS-in-JS 的输出在服务器上就已经生成，作为 `<style>` 标签嵌入 HTML。curl 拿到的 HTML 里已经包含全部 CSS。

**判断方法**：
```bash
# 检查 curl HTML 中有多少 <style> 标签
grep -c '<style' /tmp/source.html
# 如果 > 10 个，几乎肯定是 SSR 的 CSS-in-JS 输出，可以镜像
```

> 来自 Technogym 项目教训：原站用 SFCC + Mobify PWA Kit + Chakra UI（CSS-in-JS），curl HTML 包含 328 个 `<style>` 标签共 205KB CSS。一开始错误判断"CSS-in-JS 需要重建"，实际上反向代理镜像 10 分钟就跑起来了。

### JS 资源获取：403 不要放弃，加 UA 重试

```bash
# 裸 curl 可能 403（CDN 反爬）
curl -sI "https://example.com/bundle/main.js"  # → 403

# 加 User-Agent + Referer 通常就能过
curl -sI -H "User-Agent: Mozilla/5.0 ..." -H "Referer: https://example.com/" \
  "https://example.com/bundle/main.js"  # → 200
```

| 尝试顺序 | 方法 |
|----------|------|
| 1 | 裸 `curl -sI` |
| 2 | 加 `User-Agent` 头 |
| 3 | 加 `User-Agent` + `Referer` 头 |
| 4 | 让用户从 DevTools Network 保存 |

**只有 1-3 全部失败、且用户也无法提供时，才判定"JS 不可获取"。**

### 镜像不可行时 → 进入重建流程（Phase 0.5b）

---

## Phase 0.5b: Framework Discussion（仅重建时需要）

**只有镜像方案不可行（SPA 空壳、JS 完全无法获取等）时才进入此步骤。**

Analyze the original site's tech stack, then present 2-3 options to the user.

**Format — use plain language, explain every technical term:**

> **Original site uses:**
> - Page framework: Next.js (a tool that builds fast-loading websites with React)
> - Animation: GSAP (a library that controls how elements move and animate)
> - Scroll: Lenis (a library that makes page scrolling feel smooth and buttery)
> - 3D: Three.js (a library that displays 3D models in the browser)
>
> **Option A: Next.js (same as original)**
> - Pros: Can reuse original code most directly, fastest to match
> - Cons: Requires Node.js installed, slightly more complex setup
>
> **Option B: Plain HTML + CSS + JS**
> - Pros: Simplest setup, double-click to open and see the page
> - Cons: Some framework features need manual reimplementation, meaning extra code to write
>
> **My recommendation: Option X, because...**
> **You choose.**

**Non-negotiable rule: Animation/interaction libraries MUST match the original** (GSAP→GSAP, Lenis→Lenis, Three.js→Three.js). The page framework (React/Vue/HTML) can differ.

### When rebuilding in a different framework (e.g., Next.js/React)

If user chooses a different page framework (common: original is vanilla JS, clone uses Next.js), the workflow shifts from "run original code" to "rebuild with reference HTML":

**关键差异：不是跑原站代码，而是参考原站代码重写。但 Principle 0 仍然适用——所有值必须从原站提取。**

#### Preparation (before coding any component)

1. **Save reference HTML per section** — curl the original page, then split into per-section HTML files (e.g., `reference/hero.html`, `reference/footer.html`). These are the source of truth for class names and structure
2. **Download ALL assets to `public/`** upfront — don't use original site URLs as CDN. Framework image components (Next.js `Image`) frequently fail with remote URLs (optimization timeout, missing config, CORS)
3. **Extract theme tokens from original CSS** — colors, fonts, breakpoints, spacing. In Tailwind v4, define these in `globals.css` via `@theme {}` block
4. **Prettify original JS and build a function→animation mapping** — for each section, `grep` the original JS to find which animations apply

#### Per-section workflow

```
1. Read reference HTML for the section
2. ls image directory — verify all assets exist before coding
3. grep original JS for animation selectors used in this section
4. Build component: structure from reference HTML, animation from original JS
5. Build passes → user verifies visually → next section
```

#### Common traps in framework rebuilds

| Trap | Fix |
|------|-----|
| Framework image component fails silently on large files | Use plain `<img>` for assets >2MB |
| Config changes (remotePatterns, env vars) don't take effect | Restart dev server after any config file change |
| Animation doesn't fire — works in vanilla JS but not in React | Check component lifecycle: use `useEffect` or `useGSAP` hook, ensure DOM is mounted before GSAP runs |
| CSS utility classes not generated (Tailwind v4) | Add `@source "../components"` directive; verify class names match exactly |

---

## Phase 1: Setup & Run Locally

**Goal: 用 curl 抓取的原始文件在本地跑起来，确保页面能正常加载。**

### Step 1: 组装项目文件

```
project/
├── index.html          ← curl 抓取的原始 HTML
├── css/
│   └── style.min.css   ← curl 抓取的原站 CSS
├── js/
│   └── main.js         ← curl 抓取的原站 JS
└── assets/             ← 仅在需要时下载（403 的资源）
```

### Step 2: 调整资源路径

curl HTML 中的资源路径指向原站 CDN。根据策略选择：
- **保持原 URL**（开发阶段推荐）：无需修改，直接用
- **本地化**（部署前必须）：将 CDN URL 替换为本地相对路径

### Step 3: 处理运行环境差异

原站可能依赖特定的运行环境（如 Barba.js 页面过渡、Service Worker 等）。在本地静态服务器上，这些可能需要微调：
- **JS 入口调用**：检查页面初始化逻辑是否能在静态环境下正常触发（如 Barba.js 的 `once()` 回调可能缺少必要的初始化步骤）
- **滚动恢复**：添加 `history.scrollRestoration = "manual"` 防止浏览器自动恢复滚动位置
- **这些是仅有的允许"自己修改"的地方**——其余所有代码必须与原站一致

### Step 4: 本地启动验证

```bash
# 用任意静态服务器启动
python3 -m http.server 8899
# 或
npx serve .
```

打开页面，确认：
- [ ] 页面能加载，无白屏
- [ ] CSS 样式正常（字体、颜色、布局）
- [ ] JS 无报错（打开 Console 检查）
- [ ] 图片能显示

> **如果整页都跑起来了**（curl 拿到的是完整的服务端渲染 HTML + 原站 CSS/JS），直接进入 Phase 2 逐段验证。
>
> **如果是 SPA**（curl HTML 几乎为空，内容由 JS 渲染），需要用户提供浏览器渲染后的内容来补充，但必须清理 JS 运行时副作用（见 Critical Pitfalls — HTML 来源陷阱）。

### >>> MEMORY CHECKPOINT <<<
Save to memory: project file structure, which resources are local vs CDN, any environment adjustments made.

---

## Phase 2: Section-by-Section Verification（逐段对比验证）

**Goal: 逐个 section 对比原站，发现差异当场修复。每个 section 交付的是完整效果——内容、样式、动画、交互全部工作。**

**不再区分"骨架阶段"和"交互阶段"。** 因为 curl 拿到的是原站完整代码，每个 section 本来就应该是完整的。如果有差异，那就是 bug，当场修。

### 验证流程（每个 section 重复此流程）

```
Section N → 用户对比原站截图 → 列出差异 → 修复 → 用户确认 → Section N+1
```

#### Step 1: 确定 section 列表

从 HTML 中提取所有 `<section>` 或主要内容块，列出清单：

```
1. Hero (英雄区)
2. About (关于)
3. Fleet / Jet (机队)
4. Benefits (优势)
5. Global (全球网络)
6. Contact / Footer (联系/页脚)
```

#### Step 2: 逐段验证

对每个 section，请用户：
1. **打开原站**，滚动到该 section，截图
2. **打开本地页面**，滚动到同一位置，截图
3. **对比两张截图**，告知差异

#### Step 3: 差异分类与修复

用户报告差异后，**先从原站代码中找原因，不猜**：

| 差异类型 | 例子 | 处理方式 |
|---------|------|---------|
| **布局/结构错误** | 元素位置不对、缺少内容、嵌套错误 | 对比 curl HTML 与原站 DOM，修正 HTML 结构 |
| **样式差异** | 颜色、字号、间距不对 | 从原站 CSS 中 grep 提取精确值，不猜 |
| **动画/交互不工作** | Hover 无效、滚动动画不触发、文字不出现 | 从原站 JS 中提取动画代码，让用户通过 console 对比排查 |
| **图片/资源缺失** | 图片显示空白或 broken | 检查资源 URL 是否 403/路径错误，下载到正确路径 |

**原则：修完一个 section 再进入下一个。** 不要跳过问题往后走——后面的 section 可能依赖前面的 DOM 结构或 JS 初始化。

#### Step 4: 交互验证清单

对每个 section，除了静态外观，还要验证：
- [ ] **Hover 效果**：按钮、链接、导航的 hover 动画
- [ ] **滚动动画**：ScrollTrigger 驱动的元素出现/视差/缩放
- [ ] **点击交互**：手风琴展开、弹窗、导航跳转
- [ ] **响应式**：375px 和 1440px 两个宽度下都正常

### JS 相关注意事项

原站 JS 是整体初始化的（不是按 section 拆分的），所以 JS 层面的问题通常影响多个 section：
- **ScrollTrigger 动画参数**：easing、duration、trigger 位置等必须与原站 JS 完全一致（见 Core Principle #4）
- **特殊效果需要 DOM 检查**：
  - **Infinite scroll (Lenis)**：检查是否有隐藏的 bridge section
  - **3D elements**：提取完整的 position tracking 逻辑
  - **Canvas effects**：提取渲染代码（pixel manipulation、frame rate）
  - **CSS mask animations**：检查 mask-image URL 是否可访问
- **JS 源码不可读时**：用 Performance/Animations 面板录制，从时间线反向推导

### >>> MEMORY CHECKPOINT <<<
Save to memory: which sections verified, issues found and fixed, remaining sections.

---

## Phase 3: Final Polish

**Goal: 全部 section 验证通过后的收尾工作。**

1. **完整页面通测**：从头到尾滚动一遍，确认 section 之间的过渡衔接正常
2. **响应式通测**：375px / 768px / 1440px 三个断点全部检查
3. **性能检查**：Console 无报错、无大量警告
4. **资源本地化**（如果需要部署）：将所有 CDN URL 替换为本地路径，确认替换后页面仍正常

### >>> MEMORY CHECKPOINT <<<
Save to memory: final project state, remaining known differences, completion status, lessons learned.

---

## Subagent Rules (when using parallel agents)

When dispatching multiple subagents to build different sections simultaneously:

### 铁律：Subagent 禁止自由发挥（来自 Bombon 项目实战教训）

**Subagent 不是"创作者"，是"翻译器"。** 它的唯一工作是把原站 HTML 转换为 JSX，不得添加、修改、省略任何内容。

| 禁止 | 原因（实战教训） |
|------|--------------|
| 自己猜动画参数 | Bombon 项目中 subagent 猜的 `y: ±20px` 浮动动画与原站 `y: -120vh` 弹射动画完全不同，导致 Hero 糖果效果全部错误 |
| 自己发明 CSS class 名 | 导致组件合并后样式不统一，需要全部返工 |
| 自己加全局 CSS reset | Bombon 项目中 subagent 加的 `* { padding: 0 }` 覆盖了 Tailwind utility，导致所有 spacing 失效 |
| 自己写 GSAP 动画逻辑 | 必须从原站 JS 中提取精确参数，subagent 无法访问原站 JS |
| "理解意图后重写" | 重写必然引入微差异，每个微差异都是一个 visible bug |

### Subagent 的正确用法

**Subagent 只做 HTML → JSX 的机械转换：**
1. 把原站 HTML 的 class 名原样保留
2. 把 HTML 属性转为 JSX 语法（`class` → `className`，`for` → `htmlFor`，自闭合标签等）
3. 把 `<img>` 的 `src` 路径从原站 URL 改为本地路径
4. 不加任何动画代码（动画由主 agent 从原站 JS 中提取后添加）
5. 不加任何自己发明的 CSS（样式全部来自原站 class）

### Shared Style Guide (MANDATORY)

Before dispatching ANY subagent, create a project-specific style reference and include it **verbatim** in every subagent's prompt:

```
=== STYLE GUIDE (follow exactly, do not deviate) ===
Colors: primary=#ff3a1f, black=#0e0f11, light=#FFE6DC, white=#ffffff
Fonts: heading="font-druk", body="font-diatype", mono="font-diatype-mono"
Spacing: section-padding="px-5 lg:px-[1.25rem]", gap="gap-4 lg:gap-8"
Breakpoints: mobile-first, lg=1024px for desktop switch
Class convention: [copy from original — use exact original class names]
Image paths: use local paths (e.g., /images/hero.webp)
CSS variable rule: [if Tailwind v4] hardcode hex in arbitrary values, no var()
===
```

The above is an example. **Generate a project-specific version** by extracting actual values from the original site before dispatching.

### Every Subagent Prompt Must Include:
1. The complete style guide above
2. The exact HTML/JSX extracted from the original for their assigned section(s)
3. Both desktop AND mobile markup for their section(s)
4. Explicit list of asset URLs they'll need
5. **明确声明：禁止添加动画代码、禁止发明 class 名、禁止加全局 reset**
6. The FAIL-FAST rule (see CLAUDE.md subagent management)

### 动画代码必须由主 Agent 添加

```
Subagent 输出组件（纯结构+样式，无动画）
    ↓
主 Agent 从原站 JS 中提取动画参数
    ↓
主 Agent 将动画代码添加到组件中
    ↓
用户通过 console 对比验证
```

### Validation After Merge:
After all subagents complete, **verify class naming and style consistency across all sections** before showing to user. Inconsistencies between subagent outputs must be resolved before delivery.

---

## Memory Rules

Memory prevents context loss during long projects (especially after conversation compaction).

### When to Save (mandatory at each checkpoint above, plus):
- After user confirms framework choice (Phase 0.5)
- After local setup works and page loads (Phase 1)
- After each section is verified and confirmed (Phase 2)
- After discovering any "hidden mechanism" in the original (bridge sections, Canvas vs SVG, etc.)
- After any significant debugging session that produced reusable insight
- Before ending a conversation session

### What to Save:
- **Project memory**: tech stack, file structure, component list, current phase, what's done vs remaining
- **Feedback memory**: corrections the user gave (e.g., "don't guess mask gradients"), why they were wrong
- **Reference memory**: source file locations, which chunk file contains which component

### What NOT to Save:
- Code itself (it's in the files)
- Git history (use `git log`)
- Temporary debugging state

---

## Key Lessons（实战经验总结）

### 1. 服务端渲染站点（Webflow/WordPress 等）直接用 curl HTML，不要重建（来自 Farm Minerals 项目实战教训）

**如果原站是 Webflow、WordPress、Squarespace 等服务端渲染框架，方案 A（curl + 保持原代码）永远是最快最准的路径。**

- curl 拿到的就是生产代码——HTML 完整、JS 内联、CSS 从 CDN 加载
- 不要过度工程化：不需要 Next.js 重建，不需要重写动画，不需要本地化所有资源
- 只需本地化**必须本地化的文件**（CSS、JS runtime、Lottie JSON），其余保持 CDN 引用即可
- Webflow 的 IX3 交互引擎通过 HTML `data-wf-page/site` 属性初始化，不锁定域名，本地直接能跑

**判断标准：** curl 返回的 HTML 包含 `<!DOCTYPE html>` + 完整 DOM 内容 → 方案 A。curl 返回空壳（`<div id="root"></div>`）→ SPA，需要其他方案。

### 2. 资源是否需要本地化——先检查 CORS 头，再决定是否下载（来自 Farm Minerals 项目实战教训）

**在下载任何图片/视频资源之前，先用 `curl -sI` 检查 CDN 的 CORS 响应头。**

```bash
# 在下载前先检查
curl -sI "https://cdn.example.com/image.avif" | grep -i 'access-control-allow-origin'
```

| CORS 头 | 策略 |
|---------|------|
| `access-control-allow-origin: *` | **开发阶段不需要下载**，保持 CDN 引用。部署前再批量本地化 |
| 无 CORS 头 / 返回 403 | 必须下载到本地 |
| `access-control-allow-origin: https://specific-domain.com` | 必须下载到本地（只允许特定域名） |

**反面教训：** Farm Minerals 项目中先下载了 29 个 SVG/JPG，替换了路径，检查剩余引用时发现还有 285 个 AVIF/PNG。这时才检查 CORS 头发现是 `*`，于是回滚重来——先检查一个 `curl -sI` 就能省掉这些弯路。

**开发 vs 部署的资源策略：**
- **开发阶段**：CORS 允许就保持 CDN，快速迭代
- **部署前**：批量下载所有资源到本地 + 替换路径，消除对第三方 CDN 的依赖（原站可能随时更新/下线）

### 3. 反向代理镜像方案——适用于所有 SSR + JS hydration 站点（来自 Hello Bello、Technogym 项目实战教训）

**适用于所有做 JS hydration 的 SSR 框架**：Next.js、SFCC/Mobify PWA Kit、Nuxt.js、Remix 等。核心判断不是"哪个框架"，而是"JS 是否做 hydration"。

| 框架 | JS hydration? | 推荐方案 |
|------|--------------|---------|
| Webflow / WordPress / Hugo | 否 | 静态服务器即可（方案 A） |
| Next.js / Remix | 是（chunk 404 = DOM 清空） | 反向代理（方案 B） |
| SFCC / Mobify PWA Kit | 是 | 反向代理（方案 B） |
| Nuxt.js | 是（有降级但仍推荐代理） | 反向代理（方案 B） |

**方案：Node.js 反向代理**

```
浏览器 → localhost:3000 → 本地文件优先，其余透传原站
```

```javascript
// server.js 核心结构（~50-80 行）
// 1. "/" 或 "/en-US/" → 返回本地 curl HTML
// 2. 本地已有的 JS/字体/favicon → 返回本地文件
// 3. 其余请求 → https.request 透传到原站
//    关键：设置 UA + Referer 头，删除 CSP/HSTS 安全头
```

好处：
- 所有动态 JS chunk 自动从原站加载，**不需要提前发现和下载**
- CSS/字体/第三方脚本全部透传，零修改
- 图片/视频保持 CDN 引用，不占本地空间
- 新增页面只需 `curl` + 添加一行路由

**来自 Technogym 项目的新增教训：**
- CDN（CloudFront）对裸 curl 返回 403，加 `User-Agent` 头后返回 200——**403 不等于不可获取**
- CSS-in-JS（Chakra/Emotion）+ SSR = CSS 已内嵌在 HTML 的 `<style>` 标签中，**不需要单独下载 CSS 文件**
- 代理时必须删除 `content-security-policy`、`strict-transport-security`、`x-frame-options` 等安全头，否则浏览器会阻止本地加载

### 4. Cloudflare Image Resizing URL 与 srcSet 冲突（来自 Hello Bello 项目实战教训）

**问题**：Cloudflare Image Resizing CDN URL 格式为 `hellobellocdn.com/cdn-cgi/image/width=640,quality=75,format=auto/https://media.xxx/image.png`，其中 `width=640,quality=75` 的**逗号**被 HTML `srcset` 解析器当作条目分隔符，导致所有 srcSet 条目被错误拆分，图片无法加载。

**为什么原站没问题**：原站 Next.js 在客户端用 `/_next/image?url=...&w=640&q=75`（`&` 分隔参数），SSR HTML 里才用了带逗号的直接 CDN URL。本地镜像保留了 SSR HTML，所以暴露了这个冲突。

**解决方案分两层（都需要）：**

**HTML 层**：用正则把 srcSet 中 CDN URL 的逗号编码为 `%2C`

```perl
# 按 srcSet 分隔符（"NNNw," 或 "Nx,"）拆分，逐条编码 URL 中的逗号
$html =~ s{(srcSet=")([^"]*)(")}{
    # split by descriptor+comma, encode commas in each URL part
    ...
}ge;
```

**关键细节**：URL 和描述符之间的空格必须保留为真正的空格，不能编码为 `%20`。错误示例：`image.png%20640w`（描述符变成 `20640w`，无法解析）。

**JS/DOM 层**：注入 prototype setter 拦截，对抗 React hydration 覆盖

HTML 层的修复会被 React hydration 用原始未编码 URL 重新生成的 srcSet 覆盖。必须在 DOM API 层拦截：

```javascript
// 注入到 <head> 顶部，在所有 JS 之前执行
var desc = Object.getOwnPropertyDescriptor(HTMLImageElement.prototype, 'srcset');
if (desc && desc.set) {
  var origSet = desc.set;
  Object.defineProperty(HTMLImageElement.prototype, 'srcset', {
    set: function(val) {
      if (val && val.indexOf('cdn-cgi/image/') !== -1) {
        // 编码 CDN URL 中的逗号，但保留 srcSet 分隔逗号
        val = val.replace(/(https:\/\/[^\s]+cdn-cgi\/image\/[^\s]+)/g, function(url) {
          return url.replace(/,/g, '%2C');
        });
      }
      return origSet.call(this, val);
    },
    get: desc.get, configurable: true
  });
}
```

**原理**：JS 可以覆盖 HTML 属性，但无法绕过 `prototype setter` 拦截。这与品牌替换用 `::after` 伪元素（CSS 层 JS 无法触及）是同一思路——**找到 JS 覆盖链中 JS 自身无法跳过的环节**。

### 5. DOM API Prototype 拦截——对抗 JS Hydration 覆盖的通用技巧

**适用场景**：需要修改 JS 框架（React/Vue/Nuxt）运行时生成的 DOM 属性值，但 JS hydration 会覆盖 HTML 层的修改。

**已验证的拦截点：**

| 拦截点 | 方法 | 用途 |
|--------|------|------|
| CSS `::after` 伪元素 | `display:none !important` + `::after` 内容 | 品牌替换（文字/Logo） |
| `HTMLImageElement.prototype.srcset` setter | `Object.defineProperty` 重写 setter | 修复 srcSet 值（CDN URL 编码） |
| `Element.prototype.setAttribute` | 包装原函数，拦截特定属性 | 通用属性值修改 |

**不适用于**：
- JS 通过 `innerHTML` 或 `ReactDOM.render` 直接替换整个 DOM 子树（无法逐属性拦截）
- Service Worker 缓存的响应（需要在 SW 层处理）

---

## Critical Pitfalls

### HTML 来源陷阱（最常见的错误 — 来自 Jesko Jets 项目实战教训）

| 陷阱 | 症状 | 修复 |
|------|------|------|
| 用浏览器 "Save As" 保存 HTML 作为项目基础文件 | GSAP 内联 style 冲突（动画不播放或位置错误）、SplitText 双重拆分（hover 效果失效）、DOM 嵌套错乱（sticky/flex 布局崩溃） | **永远用 curl 获取原始 HTML**。浏览器保存的 HTML 只能用来"参考 JS 渲染了什么"，绝不能直接用 |
| GSAP 动画状态被固化为内联 style | 元素有 `style="opacity: 0; transform: translate(0%, 100%)"` 等，JS 动画与之冲突，hover 文字消失、图片偏移 | 对比 curl HTML（无内联 style）删除所有 GSAP 残留的 style 属性 |
| SplitText 拆分结果被固化到 HTML | `"Book the Flight"` 变成 13 个 `<div>B</div><div>o</div>...`，JS 再次 SplitText 时双重拆分 | 恢复为纯文本，让 SplitText 在运行时重新拆分 |
| 大型单行 HTML 保存时 `</div>` 闭合标签多写/少写 | CSS 布局全部失效（sticky 不生效、flex 容器内容溢出、元素嵌套在错误的父级下） | 用 curl HTML 对比，逐一修正闭合标签。如果 HTML >500KB，保存过程很容易出错 |
| 用浏览器 DOM 补充了 JS 渲染内容，但没有清理运行时副作用 | 补充的部分包含动画中间状态 | 只复制 DOM 结构和文本内容，**删除所有 `style` 属性和 `aria-hidden` 拆分残留** |

### Tailwind v4 Specific (only when using Tailwind v4)

| Trap | Symptom | Fix |
|------|---------|-----|
| `@theme` CSS variables in arbitrary values | Color silently doesn't render, no error | Hardcode hex: `text-[#ff3a1f]` |
| `:root` custom properties | Stripped by Tailwind v4 compilation | Hardcode hex, or use `@theme` with `--color-` prefix |
| Arbitrary class with uncommon units (`mr-[0.3em]`) | Class not generated | Use inline `style={{ marginRight: "0.3em" }}` |
| `border` utility without explicit color | Invisible border | Use `border-[1px] border-[#ffe6dc]` or inline style |
| **`@source` directive missing** | Utility classes used in `components/` or other non-`app/` dirs silently don't generate CSS. ALL spacing/layout/color utilities fail with no error | Add `@source "../components";` after `@import "tailwindcss"` in globals.css |
| Self-added `* { padding: 0; margin: 0 }` | Overrides Tailwind utility padding because unlayered CSS beats `@layer` CSS | Don't add global resets — Tailwind's preflight handles this. If original doesn't have it, don't add it |

These do NOT apply to Tailwind v3 or plain CSS.

### Next.js Specific

| Trap | Symptom | Fix |
|------|---------|-----|
| `Image` component with remote URL | Returns 400 even with `remotePatterns` configured | Download images to `public/` and use local paths |
| `Image` component silently fails on large files (>2-4MB) | Image simply doesn't render — no error in console | Use plain `<img>` for large assets. Next.js image optimization can choke on big PNGs |
| `remotePatterns` change requires dev server restart | New CDN domain images return 400 until restart | Always restart `next dev` after modifying `next.config.ts` |
| SVG `<path>` without `d` attribute | Hamburger menu invisible — original site sets `d` via JS | Use `<span>` elements or hardcode SVG path data |
| Dev mode "N" badge | Bottom-left circle with "N" confuses users | Not a bug — disappears in production build |
| `Image` component ref + GSAP | GSAP may not reliably control Next.js Image elements | Use plain `<img>` for GSAP-animated images, wrap in `<div>` with ref |
| **纯镜像时 React hydration 崩溃** | 页面显示 "Application error: a client-side exception has occurred"，Console 报 `ChunkLoadError` 和 React error #423 | **不要用静态服务器**。用 Node.js 反向代理：本地 HTML + `/_next/*` 透传到原站（见 Key Lessons #3） |
| **Cloudflare CDN srcSet 逗号冲突** | Console 报大量 "Failed parsing srcset"，产品图片不显示（`data-nimg="fill"` 的 img 依赖 srcSet） | HTML 层编码逗号为 `%2C` + 注入 `srcset` prototype setter 拦截 JS hydration 覆盖（见 Key Lessons #4） |
| **srcSet 修复时空格编码错误** | 描述符变成 `%20640w` 无法解析，图片仍不显示 | 只编码 URL 内部空格，**必须保留 URL 和描述符之间的真正空格**：正确 `image.png 640w`，错误 `image.png%20640w` |

### Asset Pitfalls (Universal)

| Trap | Fix |
|------|-----|
| SVG `width="100%" height="100%"` overrides CSS | Replace with viewBox dimensions |
| Hotlink returns 403 | Download just that file via DevTools → Network → Save |
| Google Fonts weight bloat | Include only weights actually used |
| Dark theme white flash on load | Set `background-color` on both `html` and `body` |

### Architecture Pitfalls (Universal)

| Trap | Fix |
|------|-----|
| Only built mobile OR desktop version | Always extract both responsive variants |
| Component not found in main JS file | Search ALL chunk files with `grep -l` |
| Quick fix breaks something else | One fix at a time, verify after each |
| Guessed animation parameters | **NEVER guess.** Extract exact values from source JS/CSS |
| Wrote own class names instead of copying original | Always copy original classes first — saves rework |
| Subagents used inconsistent styles | Mandatory shared style guide in every subagent prompt |
| Subagent invented animation code | Subagents must NEVER write animation logic — only HTML→JSX conversion |
| Added CSS reset not in original | Don't add `* { padding: 0 }` or similar unless original has it |
| Diagnosed bugs by guessing instead of checking | Use console to compare DOM/style between original and clone |
| Assumed animation type (scroll vs timeline vs loop) without checking JS | **Always grep original JS** for the animation selector to determine the actual trigger type. A scroll-scrub and a repeating timeline look similar in screenshots but are completely different implementations |
| Missing assets discovered mid-build | Before starting each section, `ls` the image directory to verify all required assets exist. Download missing ones upfront — don't discover them after the component is written |

### GSAP / Animation Library Pitfalls (Universal)

| Trap | Symptom | Fix |
|------|---------|-----|
| **`useGSAP({ scope: ref })` — trigger is the ref itself** | Animation never fires. GSAP looks for `.trigger-class` *inside* the ref, but the ref element IS the trigger | Use `ref.current` directly as the trigger and `el.querySelector()` for targets, instead of CSS selector strings |
| **Assumed scroll-scrub when original uses looping timeline** | Animation plays once on scroll instead of continuously repeating | Always `grep` original JS for the exact selector (e.g., `".split"`) to find its animation setup — check for `repeat`, `timeline`, `scrollTrigger` |
| **Premium GSAP plugins (Physics2D, MorphSVG, etc.) not available** | Animation code errors or missing effect | Approximate with standard GSAP: random `x/y/rotation` values + appropriate easing can simulate physics; bezier paths can simulate morphing |
| **SplitText runs before fonts load** | Character bounding boxes wrong, layout shifts during animation | Ensure fonts are loaded (`document.fonts.ready`) before splitting, or use `next/font` which blocks rendering until fonts are ready |
| **Multiple ScrollTrigger instances conflict** | Pinned sections overlap or jump, scroll distance incorrect | Register all plugins once at module level. Use `invalidateOnRefresh: true` for dynamic content. Kill ScrollTriggers on cleanup |
| **GSAP `.from()` on elements with CSS transitions** | Element snaps to start state then transitions instead of animating smoothly | Either remove CSS `transition` on GSAP-targeted elements, or use `.fromTo()` to be explicit about start/end states |

### Three.js / WebGL / Canvas 站点陷阱（来自 Kokuyo 项目实战教训）

| 陷阱 | 症状 | 修复 |
|------|------|------|
| **CORS 阻止跨域 3D 资源加载** | Three.js GLB/audio/texture 加载静默失败，Console 报 CORS 错误 | 必须下载**所有**资源到本地——不能用原站 URL 作为 CDN。Three.js 的 GLTFLoader、AudioLoader 等都需要同源或正确 CORS 头 |
| **KTX2 Basis Transcoder 缺失** | 3D 模型渲染为白色剪影（几何形状正确但无纹理/颜色） | 下载 `basis_transcoder.js` + `basis_transcoder.wasm` 到 JS 指定路径（通常 `assets/js/ktx2/`）。这是 Three.js 运行时动态加载的依赖，不会出现在 JS bundle 中，也不会被 `grep .glb` 找到 |
| **用 `grep` 静态分析 JS 来发现资源** | 只找到一小部分资源，页面卡在 Loading | 用服务器 404 日志迭代发现（见 Phase 0 Step 3）。JS 动态拼接路径、JSON 嵌套引用使得静态分析不可靠 |
| **JSON 短名映射到错误的本地目录** | 404 for `models/st/xxx.glb`（实际应为 `models/stationery/xxx.glb`） | 从 JS 源码中搜索场景名→目录名的映射关系，或从 404 日志推断正确路径 |
| **JS 中 `ASSET_DIR` 等配置变量未修改** | 所有资源请求指向原站绝对路径 `/sites/default/files/...`，本地 404 | 在 JS 中搜索资源基础路径变量（如 `ASSET_DIR`），替换为本地相对路径（如 `"./assets"`） |
| **一次性尝试发现所有资源** | 遗漏大量懒加载资源（如滚动到特定场景才加载的 GLB） | 分轮迭代：每轮修复 404 后刷新页面并交互，触发下一批懒加载资源，再查 404 日志 |

### JS Verbatim-Copy Pitfalls (from real project experience)

| Trap | Symptom | Fix |
|------|---------|-----|
| IIFE called with `}(0)` instead of `}()` | Animation uses elapsed time from page load (thousands of ms) instead of from animation start — effect flashes instantly or appears at random position | Copy the exact invocation pattern from source. `undefined` and `0` are NOT interchangeable when used as a base timestamp |
| String delimiter `/n` rewritten as `\n` | Text renders as one giant line instead of multi-line, overflows container | Copy string literals character-for-character. `/n` (forward slash) is an application-level separator, `\n` (backslash) is a JS escape for newline — completely different |
| setTimeout values estimated instead of extracted | Animation timing feels "off" — too fast, too slow, abrupt transitions | Extract exact ms values from source. `setTimeout(..., 200)` and `setTimeout(..., 100)` produce noticeably different feels |
| "Understood the logic, rewrote cleaner" | Multiple subtle behavior differences that each need debugging | Never rewrite. De-minify (prettify) the original, then make only the minimum changes to run standalone |
| CSS override too broad (missing state scope) | Two CSS rules fight each other — e.g., scrollytelling visible during canvas hero | Always check if the original uses class-gating (e.g., `html.active-intro`). Scope overrides with `:not(.state-class)` to avoid conflicts |
| Desktop/mobile logic merged into one path | Step-class or layout applied to wrong viewport | Check if original has separate branches for desktop vs mobile (e.g., `isMobile` parameter). Preserve all conditional branches exactly |

### Nuxt.js SSR/CSR 镜像站陷阱（来自 Fluid Glass 项目实战教训）

**场景**：原站使用 Nuxt.js (Vue SSR)，目标是"纯镜像"——最大限度使用原站代码，不自己写代码。

#### 镜像方案核心原则

保持原站 `/_nuxt/` 目录结构不变，curl HTML + 下载所有 CSS/JS/字体到本地，路径零修改。

```
project/
├── .nojekyll              ← GitHub Pages 必需（否则忽略 _ 前缀目录）
├── index.html             ← curl 首页 HTML
├── about/index.html       ← curl 其他页面
├── _nuxt/                 ← 与原站路径完全一致
│   ├── style.xxx.css
│   ├── main.js
│   ├── chunk1.js ... chunkN.js
│   └── font.woff2 ...
```

#### SSR 预渲染页面 vs CSR 客户端渲染页面

| 类型 | curl 返回 | 本地工作方式 | 处理方法 |
|------|----------|------------|---------|
| **SSR 预渲染** (如 `/`, `/about`, `/collection`) | 完整 HTML + 内嵌 `__NUXT_DATA__` | HTML 直接显示内容，JS hydrate 后接管交互 | `curl → 直接用`，最简单 |
| **CSR 客户端渲染** (如 `/projects/`) | 空壳 HTML（可能 404 状态码） | JS 加载后 fetch `_payload.json` 渲染 | `curl shell + 下载 _payload.json + 补齐所有 JS chunk` |

**判断方法**：`curl -sI "URL"` 返回 200 且 HTML 包含实际内容 → SSR。返回 404 或 HTML body 为空 → CSR。

#### CSR 页面的关键陷阱

| 陷阱 | 症状 | 修复 |
|------|------|------|
| **缺少 `_payload.json`** | 页面空白，Console 无明显报错 | `curl "https://原站/路由/_payload.json?BUILD_ID" -o 路由/_payload.json` |
| **缺少动态 import 的 JS chunk** | 页面空白，Console 报 `404 xxx.js` 和 `Failed to fetch dynamically imported module` | 从 Console 404 错误中找到缺失文件名，逐个下载。**更好的做法：主动扫描已有 JS 中引用的所有 chunk 名，批量下载** |
| **JS chunk 引用链很深** | 下载了报错的 chunk 后又出现新的 404 | 用 `grep -rohE '[A-Za-z0-9_-]{8}\.js' *.js \| sort -u` 扫描所有已有 JS，找出所有被引用但不存在的文件，一次性全部下载 |
| **用 prettified HTML 替代原始 curl HTML** | 页面空白，JS hydration 失败 | **永远用原始 curl HTML（minified）**。Prettier 会破坏内嵌的 `__NUXT_DATA__` JSON payload 结构，导致 Nuxt 无法解析 |
| **用浏览器 DOM 导出替代 curl HTML** | 页面空白或布局崩溃 | 浏览器 DOM 包含 GSAP 内联 style、Nuxt hydration 不匹配会清空 DOM。**CSR 页面必须用 curl shell + _payload.json 方式** |

#### JS Chunk 批量发现与下载流程

```bash
# 1. 下载已知 chunk（HTML 中直接引用的）
grep -oE '/_nuxt/[^"]+\.js' index.html | sed 's|/_nuxt/||' | xargs -I{} curl -s "https://原站/_nuxt/{}" -o "_nuxt/{}"

# 2. 扫描所有已有 JS，发现被引用但缺失的 chunk
grep -rohE '[A-Za-z0-9_-]{8}\.js' _nuxt/*.js | sort -u | while read chunk; do
  [ ! -f "_nuxt/$chunk" ] && echo "$chunk"
done

# 3. 批量下载缺失 chunk
# 对步骤 2 的输出逐个 curl 下载

# 4. 重复步骤 2-3 直到没有新的缺失（chunk 可能引用其他 chunk）
```

#### `.nojekyll` 文件

GitHub Pages 默认使用 Jekyll 处理，会忽略 `_` 前缀的目录（如 `_nuxt/`）。必须在根目录添加空的 `.nojekyll` 文件。

#### 镜像站品牌替换（改名/换 Logo）的正确方式

**核心问题**：Nuxt/Next 等框架的 JS hydration 会用组件代码重新渲染 DOM，覆盖你对 HTML 的修改。CMS（如 Storyblok）还会在运行时拉取原始数据，双重覆盖。

**错误方式（会被 JS 覆盖）：**
- 修改 HTML 中的文字/SVG → JS hydration 覆盖
- 修改 JS 中的 SVG render 函数 → 容易出错、不持久
- 禁用 CMS API → 破坏路由和数据加载，导致 404

**正确方式：CSS `!important` + `::after` 伪元素**

JS 可以覆盖 HTML 和内联 style，但**无法覆盖 `::after` 伪元素**。

```css
/* 1. 隐藏 JS 渲染的原始 SVG logo */
.wordmark-svg { display: none !important; }

/* 2. 用 ::after 伪元素在父容器中显示新品牌名 */
.logo[data-v-xxx]::after {
  content: "NEW BRAND";
  font-family: var(--font-f-aeonik-pro);
  font-weight: 700;
  font-size: 3.2rem;
}
```

**为什么 CSS 能赢：**
- `::after` 只存在于 CSS 层，JS 的 DOM 操作无法触及
- `display: none !important` 优先级最高，JS 渲染的元素被隐藏
- 不影响框架路由、CMS 数据获取等任何 JS 功能

**品牌替换的完整层级（按优先级依次应用）：**

| 层级 | 替换内容 | 方法 |
|------|---------|------|
| CSS | Logo、视觉标识 | `display:none !important` + `::after` 伪元素 |
| HTML | `<title>`、meta 标签、可见文字 | 字符串替换（会被 JS 覆盖但 SEO 仍有用） |
| JS chunk | 组件中硬编码的品牌文字 | 字符串替换（如 footer 版权信息） |
| `__NUXT_DATA__` | SSR payload 中的品牌文字 | 字符串替换（首次渲染会闪现正确内容） |
| `_payload.json` | CSR 页面的数据 | 字符串替换 |
| CMS API | 运行时拉取的数据 | **无法修改**——这是 CSS 覆盖方案存在的根本原因 |

### 6. Next.js 反向代理镜像：禁用 `http-proxy-middleware`，用原生 Node.js 代理（来自 Mission Control 项目实战教训）

**场景**：原站使用 Next.js (React SSR)，目标是反向代理镜像——代理所有请求到原站，仅拦截 HTML 响应注入自定义 CSS 来修改文案/图片。

#### `http-proxy-middleware` 的三重陷阱

| 陷阱 | 症状 | 根因 |
|------|------|------|
| **创建即劫持** | 你的 Express 路由（`app.get("/")`）定义在 proxy 前面，但请求仍被 proxy 处理，你的 handler 从未执行 | `createProxyMiddleware()` 在创建时就绑定到 Express 请求链，抢先于你的路由 |
| **`responseInterceptor` 不生效** | `selfHandleResponse: true` + `responseInterceptor` 配置了，但响应体未被修改，原样返回 | Express v5 + 新版 `http-proxy-middleware` 的兼容性问题，拦截器静默失败 |
| **本地 CSS 文件路由被代理** | `/mc-overrides.css` 应该返回本地 CSS，但被代理到原站返回 404 | proxy 的 `app.use("/")` 匹配所有路径，优先于 `app.get("/mc-overrides.css")` |

#### 解决方案：原生 Node.js `http` + `https` 代理

**完全不用 `http-proxy-middleware`**，用原生模块手写代理，对请求有完全控制权：

```javascript
const http = require("http");
const https = require("https");
const url = require("url");

const ORIGIN = "https://target-site.com";
const ORIGIN_HOST = "target-site.com";

const server = http.createServer(async (req, res) => {
  // 1. 本地资源覆盖
  const localAsset = getLocalAsset(req.url);
  if (localAsset) { /* 返回本地文件 */ return; }

  // 2. 首页 HTML — fetch + 修改 + 返回
  const isHomepage = req.url === "/" && req.method === "GET" && !req.headers["rsc"];
  if (isHomepage) {
    const resp = await fetch(ORIGIN + "/");
    let html = await resp.text();
    // 注入 CSS
    html = html.replace("</head>", `<style>${css}</style>\n</head>`);
    res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
    return res.end(html);
  }

  // 3. 其余请求 — https 透传到原站
  const options = {
    hostname: ORIGIN_HOST, port: 443,
    path: url.parse(req.url).path,
    method: req.method,
    headers: { ...req.headers, host: ORIGIN_HOST, referer: ORIGIN },
  };
  const proxyReq = https.request(options, (proxyRes) => {
    res.writeHead(proxyRes.statusCode, proxyRes.headers);
    proxyRes.pipe(res, { end: true });
  });
  req.pipe(proxyReq, { end: true });
});
```

#### 关键设计要点

| 要点 | 说明 |
|------|------|
| **RSC 请求必须透传** | Next.js 客户端导航发送 `RSC: 1` header 请求 flight data。检测到 `req.headers["rsc"]` 时跳过 HTML 修改，走纯代理 |
| **CSS 通过 `<style>` 内联注入** | 不要用外部 `<link>` 引用本地 CSS 文件——该 URL 会被代理到原站返回 404。直接读取 CSS 文件内容，内联到 `<style>` 标签中 |
| **`Node.prototype.textContent` 拦截会破坏 React** | 为防止 hydration 覆盖而拦截 `textContent` setter → React 内部依赖此属性，页面无限重载。**不要用 JS prototype 拦截** |
| **用 CSS `::after` 替换文案** | 品牌替换仍然用 CSS 伪元素方式（见上方品牌替换章节），这是唯一不被 React hydration 覆盖的方法 |
| **`fetch()` 代替 proxy 拦截** | 对需要修改的页面，用 `fetch()` 从原站获取 HTML → 字符串处理 → 返回。比 proxy 拦截可靠得多 |

#### 哪些情况需要此方案

- 原站是 Next.js / React SSR，你需要修改 HTML 内容（换文案、换图片、注入 CSS）
- 需要保持 Canvas/WebGL 动画、滚动效果等全部 JS 交互正常工作
- 不想下载所有 JS chunk（可能有几十个，且动态 import 链很深）

#### 哪些情况不需要

- 原站是 Webflow/WordPress 等服务端渲染框架 → curl HTML + 静态服务器即可（见 Key Lesson #1）
- 不需要修改任何内容，只需纯镜像 → 用 `http-proxy-middleware` 的纯代理模式（不开 `selfHandleResponse`）即可
- 需要完全离线部署 → 必须下载所有资源，走纯静态镜像方案
