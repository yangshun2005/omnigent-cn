# TipTap 迁移说明

已从 Lexical 迁移至 TipTap，用于 Markdown 富文本编辑器（`MarkdownRichTextViewer`）。本文件记录了已知的权衡取舍及后续工作项。

---

## 迁移原因

Lexical 实现中存在两次有损的坐标转换：

1. Lexical 树 → Lexical 规范化 Markdown（软换行折叠、字符转义、表格管道符）导致与服务器上存储的原始文件内容产生系统性偏差。
2. 通过 ±200 字符窗口搜索将 Markdown 偏移量 → 原始文件偏移量，一旦偏差超过窗口范围即失败。

结果：评论高亮会静默消失或锚定到错误范围。

TipTap 采用 ProseMirror Decorations 的方法解决了此问题：

- Decorations 从不修改文档 → Markdown 序列化是干净的。
- `doc.textBetween(0, size, "\n")` 比 Lexical 的规范化 Markdown 更接近原始文件。
- ProseMirror 位置是稳定的整数，可通过 `tr.mapping` 自动重新映射，无需自定义反向偏移代码。

---

## 已知缺点 / 后续工作项

### 1. `@tiptap/markdown` 处于 beta 阶段

**状态：** `@tiptap/markdown` 是 TipTap 官方 Markdown 扩展（属于 `ueberdosis/tiptap` monorepo 的一部分，与我们使用的其他 `@tiptap/*` 包版本节奏一致）。该团队将其标记为 **beta** 版本。

**文档中指出的已知缺陷：**

- 不支持 HTML 注释
- 表格单元格仅允许每个单元格有一个子节点

**缓解措施：** 关注其 GitHub Issue；由于它在 monorepo 中，这是最易于修补的路径。

### 2. Markdown 往返保真度不完美

`tiptap-markdown` 使用 markdown-it 进行解析，并使用自定义序列化器进行导出。它不保证完美的幂等性：

- Setext 风格标题（`Heading\n======`）→ ATX（`# Heading`）
- 紧凑与宽松列表间距可能在首次保存时被规范化
- Markdown 中嵌入的 HTML 块默认被剥离（`@tiptap/markdown` 中 `html` 默认为 `false`）
- 主题分隔线（`***`、`- - -`）始终序列化为 `---`

**影响：** 打开文件后的首次保存可能会产生轻微的空白或语法规范化，即使没有用户编辑。基线检查（`markdown === baselineRef.current`）可防止误触发脏标记，但打开文件后立即保存的用户将写入规范化版本。

**后续工作：** 针对真实的代理生成的 Markdown 文件测试往返保真度。如果发生规范化，添加保存后差异警告。

### 3. 评论锚点搜索在重复内容上仍可能遗漏

新实现会在缩放后的 `start_index` 提示（±500 字符窗口）附近的 PM 文本内容中搜索 `anchor_content`。如果相同文本出现多次且提示无法区分，则使用第一个匹配项。

这比旧的 ±200 字符窗口更好，但并非万无一失。

**后续工作（已跟踪）：** 添加 Tier-3 “上下文锚定”策略，对周围上下文（例如上一段标题）进行哈希处理，以消除相同短语的歧义。

### 4. 表格编辑用户体验有限

`@tiptap/extension-table` 需要通过工具栏显式执行行/单元格添加/删除命令。旧的 Lexical 实现也有同样的限制。

**后续工作：** 添加表格工具栏控件（插入行、插入列、删除行、合并单元格）。

### 5. 活动评论高亮通过偏移量而非 ID 匹配

`buildDecorations` 通过比较 `activeSelection.start_index` / `end_index` 与每条评论存储的偏移量来识别活动评论。同一范围内的两条评论都会收到 `md-comment-active`。

**后续工作：** 向 `ActiveSelection` 添加可选的 `id` 字段，并在激活已保存评论时填充该字段。扩展随后可在可用时优先使用 `id` 匹配，对于待处理（未保存）的选择则回退到偏移量匹配。

---

## 已删除文件

| 文件                               | 原因                                                                                                                                  |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `MarkdownEditorHelpers.tsx`        | Lexical 特定的偏移量计算（`$invertMarkdownOffset`、`computeLexicalMarkdownPointOffset`、`normalizeSoftBreaks`、自定义表格遍历器） |
| `MarkdownEditorHelpers.test.ts`    | 上述内容的测试                                                                                                                     |
| `MarkdownTableTransformer.ts`      | 自定义 Lexical 表格节点 + 转换器                                                                                                 |
| `MarkdownTableTransformer.test.ts` | 上述内容的测试                                                                                                                     |
| `MarkdownTheme.ts`                 | Lexical CSS 类主题 — 由 `index.css` 的 prose 规则替代                                                                           |

## 已添加文件

| 文件                        | 用途                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| `TipTapEditorHelpers.ts`    | `findPmRangeForComment`、`computeSelectionData` — 文本内容 ↔ PM 位置映射 |
| `TipTapCommentExtension.ts` | 用于基于 Decoration 的评论高亮的 ProseMirror 插件 + TipTap 扩展        |

## 已重写文件

| 文件                              | 变更                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------ |
| `MarkdownCommentPlugin.tsx`       | 无 Lexical；使用 TipTap `Editor`，调度重建事务              |
| `MarkdownEditorToolbar.tsx`       | 将 `useLexicalComposerContext` + dispatch 命令替换为 `editor.chain()` |
| `MarkdownRichTextViewer.tsx`      | 将 `LexicalComposer` 替换为 `useEditor` / `EditorContent`                  |
| `MarkdownRichTextViewer.test.tsx` | 模拟 TipTap 模块而非 Lexical 模块                                |