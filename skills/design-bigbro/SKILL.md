---
name: design-bigbro
description: >-
  BigBro frontend UI design system and dual-theme (light/dark) maintenance guide.
  Use whenever creating, modifying, or reviewing frontend UI, CSS stylesheets,
  design tokens, light/dark themes, or reusable components in base/frontend,
  shared/model-sdk, or model-packages/*/frontend.
---

# BigBro 前端设计系统（Codex 风格 · 深浅双主题）

## 1. 设计理念
- **Codex 风格**：中性灰阶、圆润胶囊控件、轻量浮层，克制专业，让课程内容和 3D 模型成为焦点。
- **双主题（黑白两轴配色）**：浅色（默认）与深色由 `<html data-theme="light|dark">` 驱动（见 `shared/model-sdk/src/model-sdk/theme.ts`），基座、模型工作区 iframe 与启动页同步跟随。
- **去“AI 味”**：不用无意义光效、科幻渐变球和中英双语括号堆砌（如 `操作面板 (Control Panel)`）。
- **内容大于容器**：卡片、边框和背景保持低视觉重量；层级优先靠间距和表面色差区分，其次才用分割线。

## 2. 令牌单源架构（唯一颜色来源）
- 所有应用主题取值集中在 `shared/model-sdk/src/styles/tokens.css`，由 `shared/model-sdk/src/index.css` 最先引入；基座与所有独立模型工作区 iframe 均通过它获得令牌。
- **完整深/浅双轴配色表**：按需查阅 [references/tokens.md](./references/tokens.md)，修改或核对色值时始终以 `shared/model-sdk/src/styles/tokens.css` 为代码唯一真源。
- **唯一允许本地定义主题令牌的三处例外**（且必须深浅取值同处一个文件）：
  1. L6 仪表盘拟物皮肤：`--dash-*`（`model-packages/l6/frontend/src/styles/operation-telemetry.css`）
  2. L6 示波器网格与轨迹：`--scope-*`（`model-packages/l6/frontend/src/styles/operation-scope.css`）
  3. Electron 启动页：`--startup-*`（`base/desktop/ui/startup.css`，不加载应用 CSS）

## 3. 排版、布局与组件约定
- **字体**：`Inter` 优先，回退系统无衬线字体；参数/报文/日志用等宽字体；仪表读数用 `Bahnschrift` / `Segoe UI Variable`。
- **字重与字号**：正文 `400–450`，按钮/标签 `500–550`，标题 `600`，侧栏选中项 `620`（`700` 仅用于仪表字幕等特殊场景）；UI 主字号 `13–14px`，说明文字 `12px`。
- **布局**：基座标题栏高 `36px`（`--course-header-height`），间距基准 `4/8px`，面板内边距 `12–16px`；AI 面板打开时挤压内容区（`--lesson-ai-width`）而非遮挡；3D 环节采用画布顶部悬浮玻璃胶囊工具组（`.toolbar-group` + `.cw-tool-button`），内容页顶行右侧预留 `--lesson-ai-reserve`。
- **按钮**：
  - 中性胶囊按钮：`--cw-radius-pill` + `--cw-button-bg` / `--cw-button-hover`，无边框。
  - 图标按钮：透明底 `26–28px` 方形，圆角 `8px`，悬停用 `--cw-hover`。
  - 主操作：`--cw-accent` 底配 `--cw-on-accent` 文字。
  - 危险操作：`--cw-danger` 文字配 `--cw-danger-soft` 淡底，避免大面积实心红。
  - 选中/激活：`--cw-accent-soft` 淡底配 `--cw-accent` 文字。
- **下拉框与输入**：
  - 下拉框统一使用 `shared/model-sdk/src/styles/select.css`（胶囊触发器 + 圆角 `14px` 浮层 + 对勾），禁止使用原生 `<select>` 弹层。
  - 输入框用 `--cw-input` / `--cw-field`，聚焦边框切到 `--cw-accent`，不加外发光。
- **全局交互态**（统一在 `tokens.css` 定义）：
  - 键盘焦点环：`2px solid var(--cw-focus)`，偏移 `2px`（`:focus-visible` 仅键盘可见，高对比模式回退 `Highlight`）。
  - 文字选中高亮：`::selection { background-color: var(--cw-selection); }`，浅色柔和浅蓝（白底 `#e3f0fe`）、深色柔和半透明蓝，保留原文字颜色不反白（高对比模式回退 `Highlight` / `HighlightText`）。
- **浮层与特殊组件**：菜单/浮层用 `--cw-menu-*` 与 `--cw-shadow-popover`（圆角 `8–14px`）；AI 语音小球为 `48–56px` 极简几何黄球（双主题一致，不用 3D 光球）；动效仅解释空间关系（进场 `150–200ms`，出场 `100–150ms`，悬停 `120–150ms`，尊重 `prefers-reduced-motion`）。

## 4. 红线（严禁违反）
- ❌ 在业务组件 CSS 中写 `[data-theme='light']` / `[data-theme='dark']` 覆盖或硬编码主题色值（上述三处例外除外）。
- ❌ 只改浅色或只改深色，导致另一主题对比度异常或色值缺失。
- ❌ 中英双语括号注释（如 `启动 (Start)`）。
- ❌ 大面积高饱和色块、巨大虚线空状态框、多余分割线或与侧栏重复的页内大标题。

## 5. 前端 UI 改动工作流与 Skill 同步约定
1. **改动前**：读取本 Skill 与 `shared/model-sdk/src/styles/tokens.css`（必要时查阅 [references/tokens.md](./references/tokens.md)），优先复用现有 `--cw-*` 令牌。
2. **新增颜色/交互态时**：先在 `tokens.css` 中**同时补充深色和浅色取值**，再在组件中通过 `var(--cw-*)` 消费。
3. **核验双主题**：确保修改在 `data-theme="light"` 与 `data-theme="dark"` 下均有清晰层次与足够文字对比度，且尊重 `forced-colors` / `prefers-reduced-motion`。
4. **改动后同步询问（必须执行）**：如果本次前端 UI 修改新增/调整了设计令牌、配色、全局交互态、布局规则或可复用组件视觉规范，在回复末尾**主动询问用户**：是否将本次设计变更同步更新到 `design-bigbro` Skill（含 `references/tokens.md`）与 `docs/design.md`（也可直接使用 `/learn` 同步）。
