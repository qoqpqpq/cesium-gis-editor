# Cycle 744 审计（2026-12-14 19:10）

## 目标
- **UR-1 颜色收敛收尾**：`styles.css` 硬编码色值 **66 → 0（−100%）**（cycle 743 已达 66→5，本轮清掉最后 5 处 body 装饰性极光渐变）。
- 验收：硬编码色值 −50%+（实际 −100%）；双主题（light/dark）无视觉断裂。

## 本轮变更
1. **`client/src/theme.css`**：
   - 暗色 `:root` 内新增 3 个 token：`--bg-aurora-dark`（3 段暗色径向极光）、`--bg-glow-cyan`、`--bg-glow-violet`。
   - `styles.css` `body` 用 `var(--bg-aurora-dark)`、`body::before` 用 `var(--bg-glow-cyan)`/`var(--bg-glow-violet)`（替换硬编码 rgba）。
   - **关键修复**：cycle 743 起的 UR-1 token 块（~48 + 3 个）被插到暗色 `:root` **闭合 `}` 之外**（孤立根级声明），浏览器按语法错误静默丢弃 → token 从未生效。本轮将整块移入 `:root` 内（`--ink-70` 之后、`}` 之前）。
   - 为 55 个暗定义且被使用的 token 补齐**亮主题覆写**（`:root[data-theme="light"]` 内，位于 `--ink-70` 之前）：surfaces→浅色、fg→深色、warn/info tag 浅底深字、ctx-menu/console/popup→浅色、hero/cover 渐变→浅色系、pal-1..5 双主题通用、aurora/glow→亮色等效。

## 验证
- **硬编码计数**：`styles.css` = **0**（基线 66，−100%）。
- **CSS 门禁**：`css-var-reference-guard` **9/9**、`chrome-secondary-audit` **7/7**、`css-duplication-audit` **20/20**、`light-theme-coverage-audit` **6/6**（L1 暗定义且被使用 token 均有亮覆写 = 0 缺口）。
- **回归**：`tests/run-suite.cjs` = **172/172 PASS**。
- **双主题运行时验证**（puppeteer + 服务端 dist）：
  - 暗：`--bg-aurora-dark` 解析为 3 段径向；`body` 背景 = `rgba(31,111,235,0.12)` 极光；`--pal-5`=rgb(240,80,60)、`--splitter-hover`=#2a3140、`--console-bg`=#0a0c10；console-pane 背景 #0a0c10（修复前为透明）。
  - 亮：`body` 背景 = `rgba(79,108,255,0.06)` 极光、背景色 rgb(246,248,252)；console-pane 背景 rgb(245,247,251) + 深色文字 rgb(15,23,42)、`--popup-bg`=#ffffff、`--ctx-menu-grad` 浅渐变——**无暗色块**。
- **构建**：`cd client && npx vite build` OK（6.7s，`dist/assets/index-C6FgKATQ.css` 136.31 kB）。

## 根因与修复说明
- **孤立 token 块**：cycle 743 在 `theme.css` 的 `:root { ... }`（行 7–201 闭合）**之后**、`:root[data-theme="light"]`（行 267）**之前**插入 UR-1 token 块 → 位于任何规则之外 → 浏览器丢弃。这解释了 cycle 743 回归通过但运行时 token 失效（回归测布局/结构非颜色；`.console-pane` 背景透明、`.cm-gutters` 用旧色）。本轮移回 `:root` 内。
- **亮主题缺失**：token 定义后未给亮主题覆写 → 暗值污染亮主题。已补 55 个覆写；`light-theme-coverage-audit` L1（周期 137 既有不变量）由 55 缺口 → 0 缺口。

## 结论
- UR-1 **验收达成**：硬编码色值 66→0（−100%），超额满足 −50%+；双主题无断裂（运行时逐项验证）。
- `state/cycle-state.json`：`ur1` → `{ reduction_pct: 100, status: "delivered" }`，`current_cycle`=744，`last_run_status`=completed。
- 后续：UR-1 结案；下一候选 = **UR-2 布局与密度简化**（`index.jsx` 1100 行，验收：行数下降、样式重复消除、功能零回归）。
