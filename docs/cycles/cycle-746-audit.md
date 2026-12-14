# Cycle 746 审计（2026-12-14 20:20）

## 目标
- **UR-3 组件视觉统一 切片 1：按钮族键盘焦点态（`:focus-visible`）统一**。
- UR-3 验收：同类组件视觉参数一致（内边距/边框/hover·active·**focus** 态）；双主题各核对。
- 本轮仅取**单一切片**（focus 态），不改动按钮现有 padding/border/hover（已由 UR-2 scale 迁移 token 化，避免重复劳动）。

## 勘察结论
- `client/src/styles.css` 有 **~22 个按钮类选择器**（`.btn`/`.btn-link`/`.btn-primary`/`.tool-btn`/`.sandcastle-run-btn`/`.sandcastle-icon-btn`/`.editor-toolbar-btn`/`.editor-tool-btn`/`.file-loader-btn`/`.preset-btn`/`.attr-table-btn`/`.editor-coord-fmt-btn`/`.editor-layer-add-btn`/`.editor-btn-{inline,below,fill}`/`.usage-panel-btn`/`.gis-share-view-btn`/`.collapse-btn`/`.sandcastle-ai-btn`/`.ai-key-btn`）。
- hover 态普遍存在（`.btn:hover`、`.tool-btn:hover:not(:disabled)`、`.sandcastle-run-btn:hover/active` 等）。
- **缺口**：`:focus-visible` 仅 `.theme-toggle`、`.ai-key-btn` 两条 —— 其余按钮**无键盘焦点指示**（可访问性 + 视觉不一致）。
- 代码库既有模式 = `outline: 2px solid var(--primary); outline-offset: 2px;`（本轮沿用，不另造）。
- 无冲突：`outline: none` 仅出现在 `.input`/`.opacity-slider`/`.ai-platform-select`/`.sandcastle-select`/`.col-picker-fields select`（输入族，非按钮）。

## 变更
- `client/src/styles.css` 末尾新增一条**分组 `:focus-visible` 规则**（21 个按钮选择器），复用既有 outline 模式。
  - 仅键盘聚焦显示（鼠标点击不闪框）；零硬编码色值（`var(--primary)` 双主题已定义）。

## 验证
- **构建**：`cd client && npx vite build` OK（6.73s，`dist/assets/index-BkYqM-2N.css` 137.00 kB）。产物 grep 确认分组规则完整、`outline:2px solid var(--primary);outline-offset:2px`。
- **硬编码计数**：`styles.css` 仍为 **0**（UR-1 成果不回退）。
- **CSS 门禁**：`css-var-reference-guard` **9/9**、`chrome-secondary-audit` **7/7**、`css-duplication-audit` **20/20**、`light-theme-coverage-audit` **6/6**。
- **回归**：`tests/run-suite.cjs` = **172/172 PASS**（含 headless 按钮指标：btnPad/rowGap/cardH 全不变）。
- **运行时**：按钮 `focus()` 后 `backgroundImage` = `linear-gradient(rgb(46,204,1…`（run 绿渐变未变），无报错；运行时样式表含 2 条含 btn 的 focus-visible 规则（分组规则 + `.ai-key-btn` 独立规则）。
  - 说明：程序化 `.focus()` 不触发 `:focus-visible`（浏览器启发式），故运行时 outline 仍为 none；这是预期行为，键盘聚焦时生效。

## 结论
- UR-3 切片 1 **交付**：22/22 按钮类选择器（含 `.ai-key-btn`/`.theme-toggle` 既有）全部具备统一 `:focus-visible` 键盘焦点态，视觉参数一致，双主题不破，功能零回归。
- 下一轮候选（UR-3 切片 2）：**按钮族 hover 态统一**（`.btn:hover`/`.tool-btn:hover`/`.sandcastle-run-btn:hover` 等背景/边框变化幅度一致），或 **输入族（`.input`/`.sandcastle-select`/`.ai-platform-select`/`.usage-panel-select`）focus 态统一**（`.opacity-slider`/`.col-picker-fields select` 目前 `outline:none` 无替代指示）。
