# 《家学》正文维护说明

本目录用于存放《家学》的目录与后续正式定稿正文。当前所有章节均为未发布状态（`published: false`），不含任何正文文件。

## 后续新增一章正文的步骤

1. 在 `content/` 目录下新建对应 `chapterId` 的 JSON 文件（例如总序为 `content/preface.json`，第01章为 `content/c01.json`）：

```json
{
  "chapterId": "c01",
  "html": "<p>正文段落……</p>\n<section><h3>小节标题</h3>\n<p>正文段落……</p></section>"
}
```

2. 打开 `catalog.json`，找到对应 `chapterId` 的条目，将 `"published": false` 改为 `"published": true`。

3. 提交并推送至 `main` 分支即可发布。页面会自动：
   - 重新统计已发布章节数量；
   - 将该章变为可点击阅读状态；
   - 将该章纳入「上一篇 / 下一篇」及连续阅读序列。
   - 无需修改 `jiaxue.html` 或 `wenbubai.html`。

说明：章节标识（`chapterId`）与标题分离，后续修改标题不会导致 `#c01` 等既有阅读链接失效。
