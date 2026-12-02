# Cycle 446 审计（2026-12-02 16:59，UC-5 实施）

> 本周期为用户驱动的 UC-5 修改（非空转跳过）：用户明确验收意见「左边代码窗口换可复用完整功能控件；右边重复/无用途按钮删掉，功能按钮收进统一工具栏」。

## 判定：COMPLETED（用户指定 UC-5 修改）

## 交付内容
### ① 左侧代码编辑器 → @uiw/react-codemirror（完整功能控件）
- 移除手写 `EditorState.create` + `EditorView` + 自建 updateListener/撤销栈封装（`CodeEditor.jsx` -172 行净改）。
- 换成受控 `<CodeMirror value extensions theme />`：basicSetup 默认开启 **行号 / 语法高亮 / 自动补全 / 代码折叠 / 括号匹配 / 关闭括号 / 当前行高亮 / 搜索 / 撤销重做(history)**。
- 保留：Ctrl/⌘+Enter 运行（keymap）、示例、Ask AI、截图、分享、清空、⏪撤销/↪重做（实体联动 `redoWithEntity`）。
- 复用已有 `codemirror@6` + `@codemirror/theme-one-dark`；新增依赖 `@uiw/react-codemirror@^4.25.14`。
- CSS：`.cm-host .cm-theme { height:100% }` 补 @uiw 中间层高度。

### ② 右侧冗余按钮清理
- **删**「🔑 Key」按钮（`AiSidePanel.jsx`，与顶部「AI Key」重复）+ 解构 `onOpenKeySettings` + `index.jsx` 传参（共 3 处）。
- 头部保留统一工具栏：平台选择 / 🔧 修代码 / 🤖 自动 / ⋯ 更多（UC-1 已收纳低频操作）。
- 保留：🔮 筛选（NlQueryBar）、快捷 chips、💡更多建议、输入框/发送。

## 验收
- 无头 Chrome 实测：`foldGutter:true`、`lineNumbers:true`、`activeLine:true`、`theme:true`（autocomplete/search 触发时出现）。
- 右侧面板截图确认「🔑 Key」已消失，头部只剩功能按钮。
- 门禁：`vite build` ✅；回归 `tests/run-suite.cjs` **172/172 PASS**（exit 0）。
- 敏感/调试扫描：diff 无密钥/`console.log`/本地路径/`debugger` 残留 ✅。

## 推送
- 源码提交 `c7a55ef`（feat/auto-cycle）。
- R-5203 已 resolved（cycle 445，新 PAT），可正常推送。

## 技术债 / 下一步
- TD-3301（行为变更）、设计文档 R5/R6（UI 层）仍待办，未启动。
- 待用户 UC-5 视觉验收（本次改后再次 sign-off）。
