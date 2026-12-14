# Cycle 751 审计（2026-12-15 02:20）

## 目标
- **UR-4 字体与层次 切片 2：字重与行高核对 + 档外值归一化**。
- 验收：`font-weight`/`line-height` 使用全部收敛到 token 阶梯，无档外值；零硬编码；双主题不破；功能零回归。

## 勘察结论
- **font-weight**：`--fw-*` 阶梯（`--fw-normal:400`…`--fw-extrabold:800`，5 档）定义在 `styles.css` `:root`；**71 处使用已全部 token 化，真实原始使用 0 处**（grep 命中的"5 处原始值"实为 token 定义行注释 `/* 原 font-weight:normal ×4 */`，非使用）。A11（font-weight）PASS 佐证。
- **line-height**：`--lh-*` 阶梯原 8 档，其中 `--lh-155:1.55`/`--lh-185:1.85` 为**档外值**（注释明确「档外值，待归一化」）；使用分布 `var(--lh-*)` 39 处 + 档外 8 处（1.55×7、1.85×1）。A12（line-height）PASS 佐证。

## 变更
- 归一化档外值到标准阶梯：`var(--lh-155)`(1.55) → `var(--lh-normal)`(1.5) ×7；`var(--lh-185)`(1.85) → `var(--lh-loose)`(1.7) ×1。
- 移除现已无用的 `--lh-155`/`--lh-185` 定义（2 条），行高阶梯净化为 **6 档**（`--lh-none:1`/`--lh-tight:1.1`/`--lh-snug:1.4`/`--lh-normal:1.5`/`--lh-relaxed:1.6`/`--lh-loose:1.7`）。
- 纯表现层、零硬编码。

## 验证
- **硬编码**：`styles.css` 仍 **0**。
- **构建**：`cd client && npx vite build` OK（6.53s）。
- **CSS 门禁**：`css-var-reference-guard` **9/9**（无未定义 `var(--lh-155/185)` 残留，全部引用 token 已定义）、`chrome-secondary-audit` **7/7**、`css-duplication-audit` **20/20**、`light-theme-coverage-audit` **6/6**。
- **回归**：`tests/run-suite.cjs` = **172/172 PASS**（本轮无负载时序抖动）。
- **复核**：残留 `--lh-155`/`--lh-185` 引用 = **0**；line-height 真实原始使用 = **0**。

## 结论
- UR-4 切片 2 **交付**：font-weight（0 原始使用）+ line-height（档外值归一化，阶梯净化 6 档）全部收敛到 token 阶梯；零硬编码、双主题不破、功能零回归（172/172）。
- UR-4 累计：切片 1（字号收敛）+ 切片 2（字重/行高归一化）= **2/3**。

## 下一轮候选
- **UR-4 切片 3 · 字号阶梯收口复核**：全量扫描 `--fs-*` 使用与 token 阶梯对齐，确认无档外字号、无重复声明后收口结案 UR-4（或推进至更高阶需求）。
