# 黑白两轴深浅双主题设计令牌总表

完整可直接导入的 CSS 代码见 [tokens.css](./tokens.css)，默认主题为 `light`，在根元素设置 `data-theme="light"` 或 `data-theme="dark"` 即可全局切换。

## 1. 表面与层级

| 令牌 | 用途 | 浅色轴默认 | 深色轴 |
| :--- | :--- | :--- | :--- |
| `--cw-surface-panel` | 页面与工作区底色 | `#f7f9fc` | `#18181a` |
| `--cw-surface` | 卡片、侧栏与浮层表面 | `#ffffff` | `#202022` |
| `--cw-surface-hover` | 表面悬停态 | `#e5ecf4` | `#ffffff12` |
| `--cw-ghost-bg` | 轻量幽灵底 | `#f7f9fc` | `#ffffff08` |
| `--cw-input` | 常规输入框底色 | `#edf2f7` | `#ffffff0d` |
| `--cw-field` | 设置项输入底色 | `#ffffff` | `#ffffff08` |

## 2. 文字与线条

| 令牌 | 用途 | 浅色轴 | 深色轴 |
| :--- | :--- | :--- | :--- |
| `--cw-text` | 主要文字 | `#1c2b3b` | `#f2f2f3` |
| `--cw-text-muted` | 次要说明文字 | `#4b5d70` | `#a8abb3` |
| `--cw-text-subtle` | 弱提示与占位文字 | `#4b5d70` | `#ffffff59` |
| `--cw-border` | 常规边框 | `#d3dde8` | `#ffffff1a` |
| `--cw-border-strong` | 强调边框与滑轨 | `#a2b2c5` | `#ffffff33` |
| `--cw-divider` | 分割线 | `#0000000d` | `#ffffff0f` |
| `--cw-card-border` | 卡片边框 | `#00000014` | `#ffffff14` |

## 3. 强调色与状态色

| 令牌 | 用途 | 浅色轴 | 深色轴 |
| :--- | :--- | :--- | :--- |
| `--cw-accent` | 激活、主操作与主题强调 | `#245794` 深蓝 | `#d4af37` 金属金 |
| `--cw-accent-hover` | 主操作悬停 | `#174575` | `#e4c458` |
| `--cw-accent-soft` | 激活与选中淡底 | `#e1ecf9` | `#d4af3724` |
| `--cw-on-accent` | 强调实心底上的文字 | `#ffffff` | `#18181a` |
| `--cw-success` | 成功状态前景 | `#17633f` | `#5fd08a` |
| `--cw-success-soft` | 成功状态淡底 | `#e5f4eb` | `#5fd08a1f` |
| `--cw-warning` | 警告状态前景 | `#82520d` | `#f0b46c` |
| `--cw-warning-soft` | 警告状态淡底 | `#fff3d8` | `#f0b46c1f` |
| `--cw-danger` | 危险与错误前景 | `#a32532` | `#f28b82` |
| `--cw-danger-soft` | 危险与错误淡底 | `#fce9ec` | `#f28b821f` |
| `--cw-danger-border` | 危险状态描边 | `#ddadb2` | `#f28b824d` |

## 4. 中性 Codex 风格控件与交互态

| 令牌 | 用途 | 浅色轴 | 深色轴 |
| :--- | :--- | :--- | :--- |
| `--cw-control-bg` | 下拉框与分段控件底色 | `#f1f1f1` | `#ffffff12` |
| `--cw-control-hover` | 下拉框与分段控件悬停底色 | `#e8e8e8` | `#ffffff1f` |
| `--cw-control-border` | 控件描边 | `#0000000d` | `#ffffff14` |
| `--cw-control-text` | 控件文字 | `#1f1f1f` | `#f2f2f2` |
| `--cw-control-muted` | 控件次要文字 | `#6b6b6b` | `#a3a3a3` |
| `--cw-button-bg` | 胶囊按钮底色 | `#ededed` | `#ffffff14` |
| `--cw-button-hover` | 胶囊按钮悬停底色 | `#e2e2e2` | `#ffffff21` |
| `--cw-strong` | 高对比实心按钮背景 | `#1f1f1f` | `#f2f2f2` |
| `--cw-on-strong` | 高对比实心按钮文字 | `#ffffff` | `#161616` |
| `--cw-hover` | 列表行悬停态 | `#0000000a` | `#ffffff0d` |
| `--cw-active` | 列表行按下与选中态 | `#0000000f` | `#ffffff17` |
| `--cw-focus` | 全局键盘焦点环 | `#00000040` | `#ffffff59` |
| `--cw-selection` | 文字选中柔和浅蓝底色 | `#0074f21c` | `#3b82f647` |

## 5. 浮层、阴影与圆角

| 令牌 | 用途 | 浅色轴 | 深色轴 |
| :--- | :--- | :--- | :--- |
| `--cw-menu-bg` | 下拉菜单表面 | `#ffffff` | `#262626` |
| `--cw-menu-border` | 下拉菜单描边 | `#00000012` | `#ffffff1a` |
| `--cw-item-hover` | 菜单项悬停底色 | `#f1f1f1` | `#ffffff14` |
| `--cw-menu-shadow` | 下拉菜单阴影 | `0 12px 32px #0000001c, 0 2px 6px #0000000f` | `0 16px 40px #00000066, 0 2px 8px #00000040` |
| `--cw-shadow-popover` | 通用浮层阴影 | `0 8px 24px #223a521f` | `0 8px 24px #00000080` |
| `--cw-card-shadow-hover` | 卡片悬停阴影 | `0 10px 28px #223a521a, 0 1px 3px #223a5214` | `0 10px 28px #00000059, 0 1px 3px #00000040` |
| `--cw-tooltip-bg` | 工具提示底色 | `#1c2b3b` | `#1a1b1d` |
| `--cw-tooltip-text` | 工具提示文字 | `#ffffff` | `#ffffff` |
| `--cw-tooltip-shadow` | 工具提示阴影 | `0 8px 24px #223a521f` | `0 4px 12px #0004, 0 1px 3px #0003` |
| `--cw-radius-sm` | 小圆角 | `6px` | `6px` |
| `--cw-radius-md` | 常规圆角 | `8px` | `8px` |
| `--cw-radius-lg` | 大圆角 | `12px` | `12px` |
| `--cw-radius-pill` | 胶囊圆角 | `999px` | `999px` |
