# Cycle 748 审计（2026-12-14 22:32）

## 目标
- **UR-3 组件视觉统一 切片 3：输入/下拉族 `:focus` 边框色统一**。
- 验收：输入族（`.input`/`select`/`textarea`）focus 边框色一致；零硬编码；双主题不破；功能零回归。

## 勘察结论
- 输入/下拉族 `:focus` 边框色**原 5 值**，同类不一致：
  - `var(--primary)`：`.input`、`.ai-platform-select`、`.sandcastle-select`（3 处）
  - `var(--primary-70)`：`.attr-add-field-bar`、`.print-export-row`、`.query-builder-rule`（3 处）
  - `var(--indigo-40)`：`.col-picker-fields select`（1 处）
  - `var(--primary-30)`：`.analysis-row`（1 处）
- UR-3 验收「同类组件视觉参数一致」→ 应统一。取占主导的 `var(--primary)`（3 处既有）。

## 变更（5 处，全部 `var(--primary-70)`/`var(--indigo-40)`/`var(--primary-30)` → `var(--primary)`）
- `.col-picker-fields select:focus`（保留 `outline: none`）
- `.attr-add-field-bar input:focus, .attr-add-field-bar select:focus`
- `.print-export-row input:focus, .print-export-row select:focus`
- `.query-builder-rule select:focus, .query-builder-rule input:focus`
- `.analysis-row select:focus, .analysis-row input:focus`（保留 `outline: none`）

## 验证
- **最终校验**：输入族 focus 无残留 `--primary-70`/`--primary-30`/`--indigo-40`；硬编码仍 **0**。
- **构建**：`cd client && npx vite build` OK（6.64s）。
- **CSS 门禁**：`css-var-reference-guard` **9/9**、`chrome-secondary-audit` **7/7**、`css-duplication-audit` **20/20**、`light-theme-coverage-audit` **6/6**（`--primary` 暗/亮双主题均已定义）。
- **回归**：最终全量 `tests/run-suite.cjs` = **172/172 PASS**。
  - **过程记录**：首两轮全量 171/172（`hybrid-retrieval-rrf.cjs` 失败）。排查确认该用例**无任何 CSS/前端依赖**（纯后端 hybrid 检索算法），失败为**间歇性浮点/时序抖动**（单跑 37/37 或 36/37 不定，D4 `score=0.016341 expected=0.0163934` 浮点累差 / H1 P95<30ms 时序阈值）。**非本轮 CSS 改动引入**；末轮全量恢复 172/172。
  - 记录为已知抖动项（R-5204 观测），非阻断缺陷。

## 结论
- UR-3 切片 3 **交付**：输入/下拉族 `:focus` 边框色 **5 处统一为 `var(--primary)`**，同类组件视觉参数一致，双主题不破，功能零回归（172/172）。
- UR-3 累计：切片 1（按钮 `:focus-visible`）+ 切片 2（按钮 `:active`）+ 切片 3（输入族 focus 色）= **3/4**。
- 下一轮候选：**切片 4 · 卡片/弹窗/面板/弹窗最终核验结案**（cycle 747 勘察已确认卡片/面板 token 化；剩余核验弹窗族 `.ctx-popup`/`.editor-popup-*` 后收口结案）。
