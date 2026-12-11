---
name: design-bigbro
description: >-
  Codex-style frontend UI design system and dual-theme light and dark maintenance guide.
  Use whenever creating, modifying, or reviewing frontend UI, CSS stylesheets, design tokens,
  dual themes, or reusable components such as buttons, custom selects, multi-select bars,
  segmented controls, inputs, sliders, and popovers.
---

# Codex 风格前端设计系统 · 深浅双主题规范

## 1. 设计理念
- **Codex 风格**：以中性灰阶、圆润胶囊控件和轻量浮层为核心，克制专业，让内容本身成为焦点。
- **黑白两轴双主题**：默认浅色，支持浅色与深色两套完整语义配色，通过根元素 `data-theme="light"` 与 `data-theme="dark"` 统一驱动切换。
- **去“AI 味”**：摒弃无意义光效、科幻渐变装饰以及中英双语括号堆砌，保持桌面工具软件的沉稳质感。
- **内容大于容器**：卡片、边框与背景保持低视觉重量，层级优先依靠留白间距与表面色差区分，其次才使用分割线。

## 2. 令牌单源架构
- 所有主题色值、圆角与阴影集中在单一设计令牌文件中定义，完整样式代码见 [tokens.css](./references/tokens.css)，对照色表见 [tokens.md](./references/tokens.md)。
- 业务组件样式一律只消费 `var(--cw-*)` 语义令牌，新增颜色或交互态时，先在令牌表中同时配齐浅色与深色取值，再交由组件引用。

## 3. 排版、布局与组件约定
所有核心组件的完整 CSS 与交互示例代码均已提炼在 [components.md](./references/components.md)，开发时直接复用或按需扩展。

- **字体**：正文优先使用 `Inter` 并回退系统无衬线字体，代码、参数与日志使用等宽字体。
- **字重与字号**：正文 `400` 至 `450`，按钮与标签 `500` 至 `550`，标题 `600`，侧栏选中项 `600` 至 `620`；界面主字号 `13px` 至 `14px`，说明文字 `12px`。
- **布局与间距**：间距以 `4px` 与 `8px` 为基准，常规面板内边距 `12px` 至 `16px`，顶栏高度保持紧凑，悬浮工具组采用半透明玻璃质感容器。
- **按钮**：
  - 中性胶囊按钮：圆角 `--cw-radius-pill`，背景 `--cw-button-bg`，悬停 `--cw-button-hover`，无边框。
  - 图标按钮：透明底 `28px` 方形，圆角 `8px`，悬停采用 `--cw-hover`。
  - 高对比与强调主操作：中性强对比用 `--cw-strong` 配 `--cw-on-strong`，主题强调操作用 `--cw-accent` 配 `--cw-on-accent`。
  - 危险操作：`--cw-danger` 文字配 `--cw-danger-soft` 淡底，避免大面积实心红块。
  - 选中激活态：`--cw-accent-soft` 淡底配 `--cw-accent` 文字。
- **下拉框**：采用圆角中性触发器配 `14px` 圆角自定义浮层，选中项以右侧对勾标识，不使用浏览器原生下拉弹层。
- **多选栏与分段切换栏**：多选标签栏使用胶囊按钮组，激活态切换至 `--cw-strong` 与 `--cw-on-strong`；分段切换栏以 `--cw-control-bg` 为槽底，当前项浮起为 `--cw-surface` 并附带轻阴影。
- **输入框与滑块**：输入框以 `--cw-field` 或 `--cw-input` 为底，聚焦时柔和过渡边框与外圈，不加刺眼外发光；滑块使用细轨道与圆形中性拇指，配合胶囊数值标签呈现读数。
- **全局交互态**：
  - 键盘焦点环：统一由 `:focus-visible` 提供 `2px solid var(--cw-focus)`，偏移 `2px`，仅键盘聚焦可见，高对比模式自动回退 `Highlight`。
  - 文字选中高亮：统一定义 `::selection` 底色为 `var(--cw-selection)`，浅色呈现柔和浅蓝，深色呈现柔和半透明蓝，保留原文字颜色，高对比模式回退系统选区色。
- **浮层与动效**：菜单与浮层统一使用 `--cw-menu-*` 与 `--cw-shadow-popover`，圆角 `8px` 至 `14px`；动效仅用于解释空间关系，进场 `150ms` 至 `200ms`，出场 `100ms` 至 `150ms`，悬停 `120ms` 至 `150ms`，并尊重 `prefers-reduced-motion`。

## 4. 红线规则
- 严禁在业务组件 CSS 中编写 `[data-theme='light']` 或 `[data-theme='dark']` 主题覆盖以及硬编码主题色值。
- 严禁只修改浅色或只修改深色，造成另一主题对比度异常或令牌缺失。
- 严禁在界面文案中堆砌中英双语括号注释。
- 严禁使用大面积高饱和色块、巨大虚线空状态框、多余分割线，以及与侧栏重复的页内大标题。

## 5. 开发工作流与同步约定
1. **动手前**：先查阅本 Skill、[tokens.md](./references/tokens.md) 与 [components.md](./references/components.md)，优先复用既有 `--cw-*` 令牌与组件范式。
2. **新增令牌时**：先在项目统一的令牌文件中同时补充浅色与深色取值，再于组件内通过 `var(--cw-*)` 消费。
3. **双主题核验**：完成后在 `data-theme="light"` 与 `data-theme="dark"` 下分别确认层级清晰、对比度充足，并兼容 `forced-colors` 与 `prefers-reduced-motion`。
4. **改后同步确认**：若本次前端改动新增或调整了设计令牌、双主题配色、全局交互态、布局约定或可复用组件样式，在回复末尾主动询问用户是否将变更同步回 `design-bigbro` Skill。
