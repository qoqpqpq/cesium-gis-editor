# Cycle 497 审计（2026-12-04 15:43–16:05）

## 触发（用户驱动，UC-5 右侧 UI 反馈）
- 用户贴图：AI 对话框（自然语言/解析/→代码/AI建议/报告导出）+ 代码编辑框工具栏。
- 提问：AI 对话框这些有用吗？代码编辑框按钮能否整体重设计成统一 Card？
- 用户确认：**编辑器工具栏 → 按分组统一 Card（推荐）**；AI 对话框暂未拍板（先要作用说明）。

## 变更（编辑器工具栏统一 Card，纯表现层）
- `client/src/pages/gis/CodeEditor.jsx`：`.code-dock-toolbar` → `.code-tool-card`，按钮重排进 5 个 `.tool-cluster` 分组簇：
  1. **运行**：▶ Run（Ctrl↵，主色）
  2. **编辑**：⏪ 撤销 / ↪ 重做 / 🗑️ 清空 / 📚 示例
  3. **场景**：🔄 重置 / 📸 截图 / 🔗 分享
  4. **AI**：🤖 Ask AI
  5. **控制台**：📝 N / ❌ N / 🧹 清控制台 / « 折叠
  - 功能、handler、title、禁用态全保留；无逻辑改动。
- `client/src/styles.css`：新增 `.code-tool-card`（flex-start 布局）、`.tool-cluster`（pill 分组，含 `.tool-cluster-run` 无底、`.tool-cluster-right` margin-left:auto）。gap 用已定义 `--gap-6px`（`--gap-8px` 无定义，被 css-var 守卫拦截后修正）。

## 门禁
| 检查 | 结果 |
|---|---|
| `npm run build` | exit=0（index-BgYcdbDY.js）✅ |
| 回归 `tests/run-suite.cjs` | **172/172 PASS** ✅ |
| css-var-reference-guard | **9/9 PASS**（初版用未定义 `--gap-8px` → 改 `--gap-6px`）✅ |
| 无头 `.code-tool-card` | 存在 ✅ |
| 无头 `.tool-cluster` 数量 | **5** ✅ |
| 无头按钮顺序 | Run / 撤销·重做·清空·示例 / 重置·截图·分享 / Ask AI / 清控制台·« ✅ |
| 无头 pageerror | 无 ✅ |
| 截图 | `/tmp/gis_shots/editor_card4.png` ✅ |

## 范围
- 仅 CodeEditor.jsx + styles.css；`client/dist` 未入库（重建产物）。
- 遗留：AI 对话框（NlQueryBar）处理待用户拍板；「配置底图 Token」首启弹窗为预置行为，非本改动引入。
