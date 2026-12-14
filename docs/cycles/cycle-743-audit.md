# Cycle 743 审计（2026-12-14 17:42 CST）

## 判定：DONE（UR-1 颜色收敛 起步/主要交付）

### 任务（P2，UI-REFACTOR → UR-1）
统计并迁移硬编码色值到语义 token；产出 token 清单；验收：硬编码色值 −50%+，双主题无断裂。

### 改动
| 文件 | 改动 |
|---|---|
| `client/src/theme.css` | 暗色 `:root` 新增 ~48 个语义 token（AI 面板/代码编辑器/控制台/覆盖图等深色组件；双主题下恒深色，不写亮覆盖） |
| `client/src/styles.css` | 58 处硬编码色值 → `var(--token)`；并移除 6 处死回退 `var(--x, #literal)` |

### 量化
- styles.css 硬编码色值：**66 → 5（−92.4%）**（目标 −50%，超额达成）
- 残留 5 处：`body` 装饰性极光渐变（203-205/219-220）——双主题各自定义，刻意保留，后续可再收敛
- JSX 内联硬编码色：0

### 门禁（全绿）
- CSS 三件：css-var-reference 9/9 · chrome-secondary 7/7（K0=15/15）· css-duplication 20/20
- 回归套件：**172/172**
- vite build：OK
- 双主题探测：`console-pane`/`ai-panel`/`gis-hsplitter`/`cm-gutters` 在 dark/light 下解析一致（深色组件不变），无视觉断裂

### 风险
- 纯表现层，无接口/DB/部署改动 → 低风险，无需审批。
- token 均在 `:root`（暗默认）定义，`[data-theme="light"]` 未覆盖这些深色组件变量 → 双主题值一致，符合设计。
