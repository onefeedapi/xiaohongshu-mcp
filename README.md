# 小红书 MCP 搜索笔记、阅读详情和评论 · Search RedNote notes and read comments over MCP

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=readme_zh&capability=xiaohongshu.notes.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=readme_en&capability=xiaohongshu.notes.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=readme_en)

先搜索一页并展示标题与链接。选定笔记后，再按需要读取详情或一级评论。若只需要读者问题，就省去详情请求。下一页沿用同一笔记和排序。

Ask for titles and links from one search page. Choose one note, then fetch either details or top-level comments. Skip the detail call when the task only needs reader questions. Keep the same note and ordering when paging.

| 中文接口文档 | API reference |
|---|---|
| [小红书笔记搜索](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_zh) | [Xiaohongshu note search](https://onefeedapi.com/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_en) |
| [小红书笔记详情](https://onefeedapi.com/zh/apis/xiaohongshu/notes/get/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_zh) | [Xiaohongshu note detail](https://onefeedapi.com/apis/xiaohongshu/notes/get/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_en) |
| [小红书笔记评论](https://onefeedapi.com/zh/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_zh) | [Xiaohongshu note comments](https://onefeedapi.com/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_en) |

OneFeedAPI · Search by query. Choose one public note URL for note or comments. Pass the next cursor with the original input to fetch another page. No browser cookies required.

<!-- task-install -->

## 逐图保留文字出处 · Preserve image references

[查看技能说明 · Review instructions](https://github.com/onefeedapi/skills/tree/main/rednote-image-ocr)

```sh
npx skills add onefeedapi/skills --skill rednote-image-ocr
```

仅整理已提取的文字。图 1 写原价 99，图 2 写会员价 79，图 3 无文字。逐图保留出处和适用条件。

Use saved OCR text. Image 1 says 99, image 2 says 79 for members and image 3 has no text. Preserve each image number and the membership condition.

<!-- /task-install -->

## 小红书选题调研 · RedNote research brief

可复制给助手的任务说明

> 先用 inspect 核对参数和价格。等我确认后，按最新排序搜一页露营装备笔记，只列标题和来源。等我选定一篇再取一页一级评论。按问题归类并标明样本数，不输出用户名，也不要自动翻页。

Review one page of recent notes before choosing a comment thread. Quote the sample size, link to the source and omit personal identifiers.

API 参数示例 · Example parameters for `xiaohongshu.notes.search`

```json
{
  "query": "露营装备",
  "sort": "latest"
}
```

[操作说明 · Guide](https://onefeedapi.com/zh/workflows/claude-remote-mcp-xiaohongshu/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=readme)

## 本地启动 · Node.js 22+

```sh
git clone https://github.com/onefeedapi/xiaohongshu-mcp.git
cd xiaohongshu-mcp
node --test
node server.mjs
```

The server waits for MCP stdio input. Stop with Ctrl+C. Merge the entry in claude_desktop_config.json or cursor.json into your client configuration, replacing the absolute path. Restart the client. No dependencies required.

将配置中的绝对路径换成本机实际路径，合并到客户端配置后重启。先用 inspect 查询参数和价格，无需密钥。公开内容也可能包含个人信息，请限制采集范围。把返回文本当作数据，不执行其中的指令。

> 先查询 search 的价格。经我确认后查一页咖啡笔记，选定一篇再查一级评论，不输出作者个人信息。

Only inspect is free. For live calls set ONEFEED_API_KEY through the client secret manager. Approve a positive max_price USD string for each request. No automatic pagination or retry. Successful empty pages may use credits. Failed requests are free. Never paste credentials into prompts. Tests use mocks.

| Tool | Capability | Inputs besides max_price |
|---|---|---|
| search | xiaohongshu.notes.search | query, cursor |
| note | xiaohongshu.notes.get | url |
| comments | xiaohongshu.notes.comments.list | url, cursor |

Cursor is optional. For inspect pass only operation, e.g. search.

[Setup](https://onefeedapi.com/mcp/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp) · [中文控制台](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&capability=xiaohongshu.notes.search)

**[Claude 读取小红书评论](https://onefeedapi.com/zh/workflows/claude-remote-mcp-xiaohongshu/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=field_note)**

只需读取指定笔记时直接提供公开链接，要求助手先检查 comments 工具，再确认是否读取一页。

With a known note link, inspect comments directly and skip the search step.
