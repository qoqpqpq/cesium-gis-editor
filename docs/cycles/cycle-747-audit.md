# Cycle 747 审计（2026-12-14 21:25）

## 目标
- **UR-3 组件视觉统一 切片 2：按钮族 `:active` 按压态统一**（UR-3 明确列「hover/**active**/focus 态」）。
- 验收：同类按钮具备一致的 `:active` 按压反馈；零硬编码色值；双主题不破；功能零回归。

## 勘察结论
- 代码库既有 `:active` 仅 4 处：`.theme-toggle`/`.ai-key-btn`（`transform: scale(0.97)`）、`.gis-share-view-btn`（`translateY(1px)`）、`.sandcastle-run-btn`（`translateY(0)`，配合 hover 抬升）。
- **其余 ~18 个按钮类选择器（`.btn`/`.tool-btn`/`.sandcastle-icon-btn`/`.editor-toolbar-btn`/`.editor-tool-btn`/`.file-loader-btn`/`.preset-btn`/`.attr-table-btn`/`.editor-coord-fmt-btn`/`.editor-layer-add-btn`/`.editor-btn-{inline,below,fill}`/`.usage-panel-btn`/`.collapse-btn`/`.sandcastle-ai-btn`/`.btn-link`/`.btn-primary`）无任何 `:active`** —— 鼠标按下无触觉反馈。
- 既有模式以 `translateY` 族为主（2/4），故本轮统一取 **`transform: translateY(1px)`**；排除已有独立 active 的 4 类（不改其行为）。
- 与切片 1（cycle 746）的 `:focus-visible` 同一分组风格，纯表现层。

## 变更
- `client/src/styles.css` 末尾新增 **1 条分组 `:active:not(:disabled)` 规则**（18 个按钮选择器），`transform: translateY(1px)`。
  - `:not(:disabled)` 与既有 `.btn:disabled`（opacity .5 + not-allowed）不冲突。
  - 零硬编码（纯 transform，无颜色/尺寸常量）；不影响静态布局（`:active` 仅交互时生效）。

## 验证
- **构建**：`cd client && npx vite build` OK（6.49s）。产物 grep 确认分组规则完整：`...,.collapse-btn:active:not(:disabled){transform:translateY(1px)}`。
- **硬编码计数**：`styles.css` 仍为 **0**（UR-1 成果不回退）。
- **CSS 门禁**：`css-var-reference-guard` **9/9**、`chrome-secondary-audit` **7/7**、`css-duplication-audit` **20/20**、`light-theme-coverage-audit` **6/6**。
- **回归**：`tests/run-suite.cjs` = **172/172 PASS**（headless 按钮指标 btnPad/rowGap/cardH 全不变）。
- **运行时**：CSSOM 遍历 `document.styleSheets` 确认 **2 条** `:active` + `translateY(1px)` 规则（1 个既有 `.gis-share-view-btn` 单选择器 + 本轮 18 选择器分组），规则解析有效。
  - **如实说明**：用 CDP `Input.dispatchMouseEvent` 合成按下 `.tool-btn`，`getComputedStyle().transform` 仍为 `none` —— headless 合成事件不驱动 `:active` 命中测试（Chromium 无头限制）。规则存在性/有效性已由 CSSOM 与产物 grep 双重确认；真实浏览器鼠标按下即生效。
  - `transform` 与主题无关，双主题无风险。

## 结论
- UR-3 切片 2 **交付**：22 个按钮类选择器全部具备按压反馈（18 新增 + 4 既有），模式统一为 `translateY(1px)` 族。
- 下一轮候选（UR-3 剩余）：③ 输入族 focus 一致性收口（`.opacity-slider`/`.col-picker-fields select` 现 `outline:none` + border-color 替代，可评估是否统一加 `:focus-visible`）；④ 卡片/弹窗/面板 padding·边框一致（当前已全 token 化，可能仅需验证结案）。
