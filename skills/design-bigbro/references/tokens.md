# BigBro 黑白两轴（深/浅双主题）设计令牌总表

代码唯一真源：`shared/model-sdk/src/styles/tokens.css`（主题切换逻辑：`shared/model-sdk/src/model-sdk/theme.ts`，默认 `light`）。

## 1. 表面与层级（Surfaces）

| 令牌 | 用途 | 浅色轴（Light · 默认） | 深色轴（Dark） |
| :--- | :--- | :--- | :--- |
| `--cw-surface-panel` | 页面/工作区底色 | `#f7f9fc` | `#18181a` |
| `--cw-surface` | 卡片、侧栏、浮层表面 | `#ffffff` | `#202022` |
| `--cw-surface-hover` | 表面悬停态 | `#e5ecf4` | `#ffffff12` |
| `--cw-ghost-bg` | 轻量幽灵底 | `#f7f9fc` | `#ffffff08` |
| `--cw-input` | 常规输入框底色 | `#edf2f7` | `#ffffff0d` |
| `--cw-field` | 设置项输入底色 | `#ffffff` | `#ffffff08` |
| `--cw-scene-chrome` | 3D 画布悬浮工具栏底 | `#ffffff` | `#00000073` |
| `--cw-scene-panel` | 3D 场景侧面板底 | `#f7f9fc` | `#1a1a1ef5` |
| `--cw-arc-base` / `--cw-arc-gradient` | 弧形部件选择器基底 | `#ffffff` / `0` | `transparent` / `1` |
| `--cw-cover-stage` | 课程封面 3D 展台渐变 | `radial-gradient(120% 90% at 50% 62%, #ffffff 0%, #eef2f7 58%, #e4eaf1 100%)` | `radial-gradient(120% 90% at 50% 62%, #34353a 0%, #26272b 58%, #1f2023 100%)` |
| 3D 场景默认背景（`theme.ts`） | 未自定义时的画布底色 | `#dbe3ec` | `#4d4a47` |

## 2. 文字与线条（Text & Lines）

| 令牌 | 用途 | 浅色轴（Light） | 深色轴（Dark） |
| :--- | :--- | :--- | :--- |
| `--cw-text` | 主要文字 | `#1c2b3b` | `#f2f2f3` |
| `--cw-text-muted` | 次要说明文字 | `#4b5d70` | `#a8abb3` |
| `--cw-text-subtle` | 弱提示/占位文字 | `#4b5d70` | `#ffffff59` |
| `--cw-border` | 常规边框 | `#d3dde8` | `#ffffff1a` |
| `--cw-border-strong` | 强调边框、滑轨 | `#a2b2c5` | `#ffffff33` |
| `--cw-divider` | 分割线 | `#0000000d` | `#ffffff0f` |
| `--cw-card-border` | 设置卡片边框 | `#00000014` | `#ffffff14` |

## 3. 强调色与状态色（Accent & Status）

| 令牌 | 用途 | 浅色轴（Light） | 深色轴（Dark） |
| :--- | :--- | :--- | :--- |
| `--cw-accent` | 激活、主操作、主题强调 | `#245794`（深蓝） | `#d4af37`（金属金） |
| `--cw-accent-hover` | 主操作悬停 | `#174575` | `#e4c458` |
| `--cw-accent-soft` | 激活/选中淡底 | `#e1ecf9` | `#d4af3724` |
| `--cw-on-accent` | 强调实心底上的文字 | `#ffffff` | `#18181a` |
| `--cw-success` / `--cw-success-soft` | 成功状态 | `#17633f` / `#e5f4eb` | `#5fd08a` / `#5fd08a1f` |
| `--cw-warning` / `--cw-warning-soft` | 警告状态 | `#82520d` / `#fff3d8` | `#f0b46c` / `#f0b46c1f` |
| `--cw-danger` / `--cw-danger-soft` / `--cw-danger-border` | 危险/错误状态 | `#a32532` / `#fce9ec` / `#ddadb2` | `#f28b82` / `#f28b821f` / `#f28b824d` |

## 4. 中性 Codex 风格控件与交互态（Neutral Controls & Interactions）

| 令牌 | 用途 | 浅色轴（Light） | 深色轴（Dark） |
| :--- | :--- | :--- | :--- |
| `--cw-control-bg` / `--cw-control-hover` | 下拉框、分段控件底色 | `#f1f1f1` / `#e8e8e8` | `#ffffff12` / `#ffffff1f` |
| `--cw-control-border` | 控件描边 | `#0000000d` | `#ffffff14` |
| `--cw-control-text` / `--cw-control-muted` | 控件文字 / 次要文字 | `#1f1f1f` / `#6b6b6b` | `#f2f2f2` / `#a3a3a3` |
| `--cw-button-bg` / `--cw-button-hover` | 胶囊按钮底色 | `#ededed` / `#e2e2e2` | `#ffffff14` / `#ffffff21` |
| `--cw-strong` / `--cw-on-strong` | 高对比实心按钮 | `#1f1f1f` / `#ffffff` | `#f2f2f2` / `#161616` |
| `--cw-hover` / `--cw-active` | 行悬停 / 按下态 | `#0000000a` / `#0000000f` | `#ffffff0d` / `#ffffff17` |
| `--cw-focus` | 全局键盘焦点环（`:focus-visible`） | `#00000040` | `#ffffff59` |
| `--cw-selection` | 文字选中高亮底色（`::selection`，保留原文字色） | `#0074f21c`（白底呈 `#e3f0fe`） | `#3b82f647`（深表面呈 `#273b5c`） |

## 5. 浮层、阴影与圆角（Popovers, Shadows & Radii）

| 令牌 | 用途 | 浅色轴（Light） | 深色轴（Dark） |
| :--- | :--- | :--- | :--- |
| `--cw-menu-bg` / `--cw-menu-border` / `--cw-item-hover` | 下拉菜单 | `#ffffff` / `#00000012` / `#f1f1f1` | `#262626` / `#ffffff1a` / `#ffffff14` |
| `--cw-menu-shadow` | 下拉菜单阴影 | `0 12px 32px #0000001c, 0 2px 6px #0000000f` | `0 16px 40px #00000066, 0 2px 8px #00000040` |
| `--cw-shadow-popover` | 浮层阴影 | `0 8px 24px #223a521f` | `0 8px 24px #00000080` |
| `--cw-card-shadow-hover` | 卡片悬停阴影 | `0 10px 28px #223a521a, 0 1px 3px #223a5214` | `0 10px 28px #00000059, 0 1px 3px #00000040` |
| `--cw-tooltip-bg` / `--cw-tooltip-text` / `--cw-tooltip-shadow` | 工具提示 | `#1c2b3b` / `#ffffff` / `0 8px 24px #223a521f` | `#1a1b1d` / `#ffffff` / `0 4px 12px #0004, 0 1px 3px #0003` |
| `--cw-radius-sm/md/lg/pill` | 圆角规格 | `6px / 8px / 12px / 999px` | 同左 |

## 6. 特殊本地皮肤令牌（仅限对应文件）
- **启动页**（`base/desktop/ui/startup.css`）：浅色 `--startup-bg: #f7f9fc`、`--startup-text: #1c2b3b`；深色 `--startup-bg: #10141c`、`--startup-text: #e9edf5`。
- **L6 示波器**（`model-packages/l6/frontend/src/styles/operation-scope.css`）：`--scope-grid-minor/major` 基于 `color-mix(in srgb, var(--cw-text) ...)` 随主题变化；浅色 `--scope-color-anchor: #101823`（`77%`），深色 `#fff`（`81%`）。
- **L6 仪表盘**（`model-packages/l6/frontend/src/styles/operation-telemetry.css`）：保留实体仪表 `--dash-*` 拟物皮肤。
