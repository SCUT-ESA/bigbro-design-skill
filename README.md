<div align="center">
  <img src="assets/logo.png" width="120" alt="BigBro Design Skill Logo" />
  <h1>BigBro Design Skill</h1>
  <p><strong>将 Codex 风格桌面端前端规范与双主题组件代码，沉淀为 AI 编程助手开箱即用的设计 Skill</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Skill-design--bigbro-245794?style=flat-square" alt="Skill: design-bigbro" />
    <img src="https://img.shields.io/badge/Style-Codex_%E9%A3%8E%E6%A0%BC-1c2b3b?style=flat-square" alt="Style: Codex" />
    <img src="https://img.shields.io/badge/Theme-Light_%26_Dark_%E5%8F%8C%E4%B8%BB%E9%A2%98-d4af37?style=flat-square" alt="Theme: Light & Dark" />
    <img src="https://img.shields.io/badge/Tokens-50_%E4%B8%AA%E9%80%9A%E7%94%A8%E4%BB%A4%E7%89%8C-245794?style=flat-square" alt="Tokens: 50" />
    <img src="https://img.shields.io/badge/Org-SCUT--ESA-1c2b3b?style=flat-square" alt="Org: SCUT-ESA" />
  </p>
</div>

---

## 为什么做

多次让 AI 助手协助编写前端页面时，界面风格容易逐渐走样：今天新加的设置页用了荧光渐变按钮和原生浏览器下拉框，明天新做的工具栏换了一套深灰底色，切换到深色模式后，文字和边框又出现发灰、刺眼或对比度失衡。

举个常见场景：用户刚在浅色界面里流畅地操作顶部玻璃工具条和自定义下拉菜单，切到深色主题准备夜间使用时，某个弹窗因为写了固定白底而突兀亮起，整体质感瞬间断裂。

本仓库从桌面端实战项目中提炼出通用、去业务耦合的 **Codex 风格前端设计 Skill**，配套可直接复用的设计令牌与组件代码。每次让 AI 创建、修改或评审界面，都能沿着同一套克制、干净、深浅一致的视觉语言落地。

---

## 做了什么

| 模块 | 核心内容 | 你能得到什么 |
| :--- | :--- | :--- |
| **[核心设计规范](skills/design-bigbro/SKILL.md)** | 涵盖设计理念、排版字重、控件约定、全局交互态与红线规则 | AI 助手写界面前先读取规范，直接输出风格统一的桌面与网页端界面 |
| **[双轴令牌样式表](skills/design-bigbro/references/tokens.css)** | 50 个 `--cw-*` 通用 CSS 变量，成对内置浅色与深色取值及焦点选区规则 | 直接复制到项目即可拥有完整的双主题切换底座 |
| **[设计令牌速查表](skills/design-bigbro/references/tokens.md)** | 按表面、文字线条、强调状态、中性控件与浮层圆角分门别类展示色值 | 查阅或扩展配色时一目了然，确保浅色与深色始终成对维护 |
| **[组件样式与示例](skills/design-bigbro/references/components.md)** | 提取按钮家族、自定义下拉框、多选栏、分段切换栏、输入框、中性滑块与浮层提示代码 | 附带完整 CSS 与 HTML 及 React 交互示例，复制即用 |
| **[同步约束规则](rules/design-bigbro-sync.md)** | 修改前端界面后主动提醒同步更新 Skill | 规范随项目迭代持续演进，保持文档与代码一致 |

### 核心配色速览

| 视觉角色 | 默认浅色主题 | 深色主题 | 适用场景 |
| :--- | :--- | :--- | :--- |
| 页面底色 | `#f7f9fc` | `#18181a` | 工作区与主画布背景 |
| 表面与浮层 | `#ffffff` | `#202022` | 卡片、侧栏与弹层基底 |
| 主要文字 | `#1c2b3b` | `#f2f2f3` | 标题与正文阅读 |
| 主强调色 | `#245794` 深蓝 | `#d4af37` 金属金 | 主操作与选中激活态 |
| 胶囊按钮底色 | `#ededed` | `#ffffff14` | 中性操作按钮与工具控件 |
| 文字选中高亮 | `#0074f21c` 柔和浅蓝 | `#3b82f647` 半透明蓝 | 保留原文字色的柔和选区 |

---

## 怎么做的

这套规范从实际桌面端工程提炼并剥离了特定业务耦合，落地上抓住了三件事：

1. **一套颜色源头管到底**  
   50 个通用 `--cw-*` 变量集中在 [tokens.css](skills/design-bigbro/references/tokens.css) 中定义，浅色与深色成对配齐。页面与弹窗统一消费语义变量，在根元素切换 `data-theme` 即可全局响应换肤。
2. **把“克制感”拆成可直接复制的组件代码**  
   把按钮、自定义下拉框、多选标签栏、分段切换栏、搜索输入框、中性滑块与浮层提示逐一抽成干净代码放进 [components.md](skills/design-bigbro/references/components.md)。AI 助手读取后即可照着真实样式范式生成界面，兼顾键盘导航与无障碍交互。
3. **写完代码顺手反哺规范**  
   把 [design-bigbro](skills/design-bigbro/SKILL.md) 与 [同步规则](rules/design-bigbro-sync.md) 搭配使用，每次调整前端设计变量或通用组件后，助手会主动询问是否同步回 Skill，持续沉淀经验。

---

## 做的效果如何

| 维度 | 沉淀前 | 使用 `design-bigbro` 后 |
| :--- | :--- | :--- |
| **主题一致性** | 颜色散落在各个页面样式中，切换深浅主题容易遗漏 | **50 个** `--cw-*` 通用令牌双轴配对，深浅模式一键对齐 |
| **组件落地效率** | 每次都要反复描述胶囊按钮、下拉浮层和多选栏细节 | 内置 **6 大类**常用组件完整样式与示例代码，直接复用 |
| **视觉克制度** | 容易冒出荧光按钮、原生下拉弹层与双语括号文案 | 统一中性灰阶、圆角浮层、键盘焦点环与柔和浅蓝选区 |
| **跨项目复用** | 绑定在单个业务仓库中，难以直接迁移 | 彻底剥离项目路径与业务耦合，按标准 Skill 结构即装即用 |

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

将 `skills/design-bigbro` 目录复制到对应工具的技能目录即可生效：

- **Antigravity 与通用项目级**：`.agents/skills/design-bigbro`
- **Claude Code**：`.claude/skills/design-bigbro`
- **Codex**：`.codex/skills/design-bigbro`

如需启用修改 UI 后自动提醒同步 Skill 的约束，可将 `rules/design-bigbro-sync.md` 一并复制到项目的 `.agents/rules` 目录。

### 仓库结构

```text
bigbro-design-skill
├── assets
│   └── logo.png                             # 仓库徽标
├── rules
│   └── design-bigbro-sync.md                # UI 改动后同步 Skill 的约束规则
├── skills
│   └── design-bigbro
│       ├── SKILL.md                         # 核心设计系统 Skill
│       └── references
│           ├── tokens.css                   # 可直接导入的 50 个双主题令牌表
│           ├── tokens.md                    # 深浅双轴配色速查表
│           └── components.md                # 按钮、下拉框、多选栏等组件示例代码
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
      <sub>前端设计系统、双轴令牌架构与组件范式沉淀维护</sub>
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
