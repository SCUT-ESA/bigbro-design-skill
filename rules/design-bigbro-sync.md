---
description: Enforce design-bigbro dual-theme UI skill usage and prompt syncing style changes back to the skill.
---

# BigBro 前端 UI 规范与 Skill 同步约束

- 修改 `base/frontend`、`shared/model-sdk` 或 `model-packages/*/frontend` 的 UI、样式、组件或主题时，必须先激活并遵循 `design-bigbro` Skill；新增颜色或交互态必须在 `shared/model-sdk/src/styles/tokens.css` 同时提供深色与浅色取值。
- 若本次改动变更了设计令牌、双主题配色、全局交互样式、布局约定或可复用组件视觉规范，完成后**必须主动询问用户**：是否将该改动同步更新到 `.agents/skills/design-bigbro/`（及 `docs/design.md`）或通过 `/learn` 持久化。
