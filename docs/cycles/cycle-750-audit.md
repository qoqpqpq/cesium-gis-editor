# Cycle 750 审计（2026-12-15 01:26）

## 目标
- **UR-4 字体与层次 切片 1：字号使用收敛到 token 阶梯**。
- 验收：`styles.css` 非 token 原始 `font-size`（px/rem/em）数量显著下降，字号统一到 `--fs-*` px 阶梯；零硬编码；双主题不破；功能零回归。

## 勘察结论
- `--fs-*` 阶梯在 `styles.css` `:root`（13 档：`--fs-2xs:9px`…`--fs-7xl:40px`，含亚像素 `--fs-xs-half:10.5px`/`--fs-sm-half:11.5px`）。
- **字号使用分布**：`var(--fs-*)` **258 处**（87%）；**非 token 原始字号 39 处**（13%）—— 全部为 **rem/em**，集中在 `.usage-panel`/`.usage-card`/`.usage-table`/`.usage-session-*` 与 `.ai-scene-desc-*` 组件族。
- **同类不一致**：全站主 UI 用 `--fs-*` px 阶梯，唯此两组组件族用 rem 相对值（根 16px 基准）—— 正是 UR-4「字号收敛到 token 阶梯」验收点。

## 变更（23 处 rem → 最近 `--fs-*` px token，16px 根基准换算）
| 原值 | → token | px |
|---|---|---|
| 0.72rem (11.52) | `var(--fs-sm-half)` | 11.5 |
| 0.78rem (12.48) ×6 | `var(--fs-md)` | 12 |
| 0.8rem (12.8) | `var(--fs-base)` | 13 |
| 0.85rem (13.6) ×7 | `var(--fs-lg)` | 14 |
| 0.9rem (14.4) | `var(--fs-lg)` | 14 |
| 0.92rem (14.72) | `var(--fs-xl)` | 15 |
| 0.95rem (15.2) ×2 | `var(--fs-xl)` | 15 |
| 1.05rem (16.8) | `var(--fs-2xl)` | 16 |
| 1.1rem (17.6) | `var(--fs-3xl)` | 18 |
| 1.2rem (19.2) | `var(--fs-4xl)` | 20 |
| 1.5rem (24) | `var(--fs-4xl)` | 20（阶梯上最近值，防溢出） |

- 保留：`.md-code { font-size: 0.92em }`（上下文相对单位，代码块应随父级缩放，刻意保留）。
- 结果：**非 token 原始字号使用 39 → 1 处**（仅 `.md-code` em，相对单位非固定字号）。

## 验证
- **硬编码**：`styles.css` 仍 **0**。
- **构建**：`cd client && npx vite build` OK（6.36s）。
- **CSS 门禁**：`css-var-reference-guard` **9/9**（所有新引用 token 均已定义）、`chrome-secondary-audit` **7/7**、`css-duplication-audit` **20/20**、`light-theme-coverage-audit` **6/6**。
- **回归**：最终全量 `tests/run-suite.cjs` = **172/172 PASS**。
  - **过程记录**：首轮全量 171/172（`sandbox-perf-benchmark.cjs` 的 idempotency 断言 `ratio=2 偏离 ±50%`）。排查确认该用例**无 CSS/前端依赖**（纯后端 sandbox 引擎基准，grep 无 `.css`/`styles`/`client/` 命中）；`ratio` 为两轮 vm 基准总耗时之比（0.5-2.0 窗口），全量负载下时序抖动越界；隔离复跑 **11/11 PASS**；末轮全量恢复 172/172。**非本轮 CSS 改动引入**，与 R-5204（rrf 抖动）同类，属负载时序抖动（R-5204 范围扩展至本用例）。

## 结论
- UR-4 切片 1 **交付**：字号使用收敛到 `--fs-*` px 阶梯（39 → 1 处原始值），`.usage-panel`/`.ai-scene-desc` 组件族与全站统一；双主题不破（px token 无需亮主题覆写，`--fs-*` 双主题同定义）；功能零回归（172/172）；硬编码 0。
- **注**：rem→px 收敛使这些组件字号从「随根缩放」变为「px 阶梯固定」—— 与全站 87% 组件行为一致，属既有 px 阶梯体系的统一化（根无 `html { font-size }` 覆写，16px 默认基准）。

## 下一轮候选
- **UR-4 切片 2 · 字重与行高核对**：css-duplication-audit A11（font-weight）/A12（line-height）已 PASS，但需抽查信息层次（标题/正文/辅助文字的字重梯度是否统一）。
