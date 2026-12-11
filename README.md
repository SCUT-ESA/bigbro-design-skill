<div align="center">
  <img src="assets/logo.png" width="120" alt="BigBro Design Skill Logo" />
  <h1>BigBro Design Skill</h1>
  <p><strong>把 BigBro 桌面端的 Codex 风格与黑白双轴双主题规范，沉淀成 AI 编程助手开箱即用的前端设计 Skill</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Skill-design--bigbro-245794?style=flat-square" alt="Skill: design-bigbro" />
    <img src="https://img.shields.io/badge/Style-Codex_%E9%A3%8E%E6%A0%BC-1c2b3b?style=flat-square" alt="Style: Codex" />
    <img src="https://img.shields.io/badge/Theme-Light_%26_Dark_%E5%8F%8C%E4%B8%BB%E9%A2%98-d4af37?style=flat-square" alt="Theme: Light & Dark" />
    <img src="https://img.shields.io/badge/Tokens-55_%E4%B8%AA%E7%BB%9F%E4%B8%80%E4%BB%A4%E7%89%8C-245794?style=flat-square" alt="Tokens: 55" />
    <img src="https://img.shields.io/badge/Org-SCUT--ESA-1c2b3b?style=flat-square" alt="Org: SCUT-ESA" />
  </p>
</div>

---

## 为什么做

多人或多次让 AI 助手协助写前端界面时，页面风格很容易越改越散：今天新加的设置页用了大块渐变按钮和浏览器原生下拉框，明天新做的工具栏换了一套深灰底色，切换浅色与深色模式后，文字和边框又出现发灰、刺眼或对比度失衡。

举个日常例子：在桌面教学软件里，用户刚在浅色画布上拖动 3D 模型、点击顶部悬浮的玻璃胶囊按钮，切到深色模式准备查看示波器波形时，如果某个侧边栏写了死色值，整块面板就会突兀地亮成一片白，直接打断专注体验。

把 **BigBro（大师兄 3D 智慧教育平台）** 打磨成型的 **Codex 风格前端规范** 抽取成独立 Skill 后，每次让 AI 创建、修改或评审前端界面，都能沿着同一套克制、干净、双主题一致的视觉语言工作。

---

## 做了什么

| 模块 | 核心体验 | 你能得到什么 |
| :--- | :--- | :--- |
| **[核心设计规范](skills/design-bigbro/SKILL.md)** | 54 行精炼指令，覆盖设计理念、排版字重、胶囊控件、下拉浮层、交互态与动效边界 | AI 助手在写样式前先读取规范，直接输出风格统一、去“AI 味”的桌面端界面 |
| **[双轴令牌总表](skills/design-bigbro/references/tokens.md)** | 完整收录浅色（默认深蓝 `#245794`）与深色（金属金 `#d4af37`）两套配色映射 | 表面层级、文字线条、状态色、中性控件与阴影圆角成对可查，换肤自然协调 |
| **[同步约束规则](rules/design-bigbro-sync.md)** | 修改前端界面后主动提醒同步更新 Skill 与设计文档 | 规范随着业务迭代持续演进，避免代码样式与文档越走越远 |

### 核心配色速览（黑白两轴双主题）

| 视觉角色 | 浅色主题（默认） | 深色主题 | 适用场景 |
| :--- | :--- | :--- | :--- |
| 页面底色 | `#f7f9fc` | `#18181a` | 工作区与画布背景 |
| 表面与浮层 | `#ffffff` | `#202022` | 卡片、侧栏、弹层基底 |
| 主要文字 | `#1c2b3b` | `#f2f2f3` | 标题与正文阅读 |
| 主强调色 | `#245794`（深蓝） | `#d4af37`（金属金） | 主操作、选中激活态 |
| 胶囊按钮底色 | `#ededed` | `#ffffff14` | 中性操作按钮与工具控件 |
| 文字选中高亮 | `#0074f21c`（柔和浅蓝） | `#3b82f647`（半透明蓝） | 保留原文字色的柔和选区 |

---

## 怎么做的

这套规范从 BigBro 真实桌面端项目提炼而来，落地上抓住了三件事：

1. **一份颜色源头管到底**  
   所有常规界面的颜色、边框、阴影与圆角集中定义在同一份语义变量里，浅色与深色成对配齐。主窗口、独立嵌入工作区与悬浮工具栏统一读取这套变量，切主题时整套界面同步响应；只有仪表盘、示波器与启动页三类特殊皮肤保留独立局部配色，职责边界一目了然。
2. **把“克制感”拆成可执行细节**  
   将抽象的“好看、像 Codex”落成清晰可核对的标准：标题栏高度 `36px`、间距基准 `4/8px`、中性按钮用圆润胶囊、图标按钮用 `26–28px` 轻圆角透明底、下拉框用 `14px` 圆角自定义浮层配对勾、键盘操作显示统一焦点环、微动效控制在 `100–200ms` 并尊重系统减少动态效果偏好。
3. **写完代码顺手反哺规范**  
   将 [design-bigbro](skills/design-bigbro/SKILL.md) 与 [同步规则](rules/design-bigbro-sync.md) 搭配使用：每次改完前端设计变量或通用组件，助手会在收尾时询问是否同步回 Skill，让经验持续沉淀。

---

## 做的效果如何

| 维度 | 沉淀前 | 使用 `design-bigbro` 后 |
| :--- | :--- | :--- |
| **主题一致性** | 颜色分散在多个组件样式里，切换深浅主题容易漏改 | **55 个** `--cw-*` 语义令牌集中双轴配对，深浅模式一键对齐 |
| **控件风格** | 按钮、下拉框与焦点样式因页面而异，偶现“AI 味”荧光与双语括号 | 胶囊按钮、玻璃悬浮工具组、自定义下拉浮层、焦点环与选区高亮全部统一 |
| **AI 协作成本** | 每次新开对话都要重复口述“要像 Codex、要克制、要兼顾深浅色” | 共 **126 行**精炼文档（`SKILL.md` 54 行 + `tokens.md` 72 行），加载即生效 |
| **复用范围** | 停留在单个仓库的口头约定 | 打包为标准 Agent Skill，跨项目安装或直接拷贝目录即可复用 |

---

## 快速体验

### 方式一：通过 `skills` CLI 一键安装

```bash
npx skills add SCUT-ESA/bigbro-design-skill
```

### 方式二：手动拷贝到你的项目或全局目录

```bash
git clone git@github.com:SCUT-ESA/bigbro-design-skill.git
```

将 `skills/design-bigbro` 复制到对应工具的技能目录即可生效：

- **Antigravity / 通用项目级**：`.agents/skills/design-bigbro/`
- **Claude Code**：`.claude/skills/design-bigbro/`
- **Codex**：`.codex/skills/design-bigbro/`

如需启用“修改 UI 后自动提醒同步 Skill”的工作流约束，可一并将 `rules/design-bigbro-sync.md` 复制到项目的 `.agents/rules/` 目录。

### 仓库结构

```text
bigbro-design-skill/
├── assets/
│   └── logo.png                             # BigBro 项目徽标
├── rules/
│   └── design-bigbro-sync.md                # UI 改动后同步 Skill 的约束规则
├── skills/
│   └── design-bigbro/
│       ├── SKILL.md                         # 核心设计系统 Skill（54 行）
│       └── references/
│           └── tokens.md                    # 深/浅双轴完整设计令牌总表（72 行）
└── README.md
```

---

## 维护团队

<table>
  <tr>
    <td align="center" width="220">
      <a href="https://github.com/tianma-afk">
        <img src="https://avatars.githubusercontent.com/u/183824852?v=4" width="68" alt="tianma-afk" /><br />
        <strong>Xiangbo Sun</strong><br />
        <code>@tianma-afk</code>
      </a><br />
      <sub>BigBro 前端设计系统、深浅双轴令牌架构与 Skill 沉淀维护</sub>
    </td>
    <td align="center" width="220">
      <a href="https://github.com/SCUT-ESA">
        <img src="https://avatars.githubusercontent.com/u/283635999?v=4" width="68" alt="SCUT-ESA" /><br />
        <strong>华园嵌入式</strong><br />
        <code>@SCUT-ESA</code>
      </a><br />
      <sub>华南理工大学嵌入式协会开源仓库维护组织</sub>
    </td>
  </tr>
</table>
