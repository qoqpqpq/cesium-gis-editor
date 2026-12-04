# Cycle 478 审计（2026-12-04 09:45–09:58）

## 触发
- 用户对编辑器提问作答：选「**去掉 CM 自动补全/折叠/搜索/括号匹配/关闭括号/活动行高**」（未选工具栏按钮精简/分组收纳）。

## 变更（UC-5 编辑器精简）
- `client/src/pages/gis/CodeEditor.jsx`：
  - `<CodeMirror>` 加 `basicSetup={false}`（@uiw 默认全开 → 改为手选子集）。
  - `editorExtensions` 重构为精简子集：保留 `lineNumbers / highlightActiveLineGutter / highlightSpecialChars / history / drawSelection / dropCursor / allowMultipleSelections / indentOnInput / indentUnit / syntaxHighlighting(defaultHighlightStyle) / rectangularSelection / crosshairCursor / highlightSelectionMatches / keymap(defaultKeymap+historyKeymap+indentWithTab)`。
  - 移除：`foldGutter / autocompletion / bracketMatching / closeBrackets / searchKeymap / highlightActiveLine`（用户判定无实际意义）。
  - 保留并优先：Ctrl/⌘+Enter 运行 keymap、Ctrl+Shift+Z/Ctrl+Y 重做（+实体回退）keymap、`javascript({jsx:true})`、`oneDark` 主题、`onCreateEditor`/`onChange` 原有链路。
  - 新增导入：`@codemirror/state`（EditorState）、`@codemirror/language`（syntaxHighlighting/defaultHighlightStyle/indentOnInput/indentUnit）、`@codemirror/commands`（history/defaultKeymap/historyKeymap/indentWithTab）、`@codemirror/search`（highlightSelectionMatches）。

## 门禁
| 检查 | 结果 |
|---|---|
| `npm run build` | exit=0（`index-Kr5HE_6s.js` 172.56 kB）✅ |
| 回归 `tests/run-suite.cjs` | **172/172 PASS** ✅ |
| 无头：`.cm-editor` 挂载 | ✅ |
| 无头：`.cm-lineNumbers` | 存在（行号保留）✅ |
| 无头：`.cm-foldGutter` | **不存在**（折叠已移除）✅ |
| 无头：`.cm-tooltip-autocomplete` | **不存在**（自动补全已移除）✅ |
| 无头：工具栏 | 🗑️ / 🔄 / 📸 截图 / ⏪ 撤销 / ↪ 重做 / 🔗 分享 / 🧹 清空 / « 完整 ✅ |
| 截图 | `/tmp/gis_shots/editor_trimmed.png`（行号+语法高亮，无折叠/补全）✅ |

## 范围
- 仅 `CodeEditor.jsx` 源码；无新依赖（子包均已在 node_modules）；`client/dist` 未入库（重建产物）。

## 遗留
- 用户对右侧「很多功能没实际意义」仍可能再细化（本轮仅落地左侧 CM 精简；工具栏按钮精简/分组未选，不擅自改）。
- UC-5 复验：左侧精简已落地；等待用户验收「满意/还想改」。
