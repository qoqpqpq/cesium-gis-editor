# Cycle 752 审计（2026-12-15 03:20）

## 目标
- **UR-4 字体与层次 切片 3：字号阶梯收口复核 + JSX 内联字号/字重 token 化** → **UR-4 收尾结案**。

## 勘察结论
- `--fs-*` 阶梯 **15 档全部定义且全部使用**（283 处 `var(--fs-*)`，无死 token；`--fs-xs-half:10.5px`/`--fs-sm-half:11.5px` 为亚像素等值保留，注释「等值保留」）。
- styles.css 真实原始字号：仅 `.md-code` 0.92em（上下文相对单位，刻意保留）；theme.css 原始 font-size：**0**。
- **发现真实缺口**：`ImageryTokenDialog.jsx` **2 处 JSX 内联硬编码** `fontSize: 13`（= `--fs-base:13px`）、`fontWeight: 600`（= `--fw-semibold:600`）。全量扫描 client/src 仅此 2 处（其余组件无内联 fontSize/fontWeight）。
- 无同选择器重复 font-size 声明（检测命中的"重复"为 `:root` token 定义块注释误报）。

## 变更
- `ImageryTokenDialog.jsx` 2 处（天地图/ion Token 标题）：`fontSize: 13` → `fontSize: 'var(--fs-base)'`、`fontWeight: 600` → `fontWeight: 'var(--fw-semibold)'`。
- 结果：**client/src 内联 fontSize/fontWeight 硬编码 0 处**；字号/字重全部收敛到 `--fs-*`/`--fw-*` token 阶梯。
- 纯表现层；不触碰该文件其余内联样式（`rgba` 背景/`borderRadius` 等属 UR-1/UR-2 残留候选，非本轮 UR-4 范围）；不触碰 emoji（用户 emoji→SVG 指令限定 AI 面板，本 Dialog 非 AI 面板）。

## 验证
- **构建**：`cd client && npx vite build` OK（6.50s）。
- **CSS 门禁**：`css-var-reference-guard` **9/9**、`chrome-secondary-audit` **7/7**、`css-duplication-audit` **20/20**、`light-theme-coverage-audit` **6/6**（`--fs-base`/`--fw-semibold` 双主题同定义，无亮主题覆写需求）。
- **回归**：`tests/run-suite.cjs` = **172/172 PASS**（本轮干净）。
- **复核**：client/src 内联 fontSize/fontWeight 残留 = **0**；死 token = **无**。

## UR-4 收尾结案（验证式闭环）
| 切片 | 内容 | 状态 |
|---|---|---|
| 1（cycle 750） | 字号使用收敛到 token 阶梯（23 处 rem→px token，原始字号 39→1） | ✅ |
| 2（cycle 751） | 字重与行高核对 + 档外值归一化（--lh-155/185 → 阶梯，净化 6 档） | ✅ |
| 3（cycle 752） | 字号阶梯收口复核 + JSX 内联字号/字重 token 化（2 处 → --fs-base/--fw-semibold） | ✅ |

- **验收核对**：字号使用收敛到 `--fs-*` px 阶梯（原始字号 39→1，仅 `.md-code` 0.92em 相对单位刻意保留）；字重收敛到 `--fw-*`（0 原始使用）；行高收敛到 `--lh-*` 6 档（0 档外值）；JSX 内联字号/字重 **0**；死 token **无**；硬编码 **0**（UR-1 不回退）；双主题不破；功能零回归（172/172）。
- **结论**：UR-4 满足验收，**结案（delivered）**。

## 下一轮
- **UI-REFACTOR 四阶段（UR-1/2/3/4）全部结案**。活动池需从进度池顶部核对剩余 P2 项；如无新需求，按运行手册判定（可能标记 skipped 或转入 P0/P1 池）。
- **注**：`ImageryTokenDialog.jsx` 其余内联硬编码（`background: rgba(251,191,36,0.08)`、`borderRadius: 6`）为 UR-1/UR-2 残留候选，可作后续收口项（待评估是否纳入新切片）。
