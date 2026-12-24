# 小红书 MCP 搜索笔记、阅读详情和评论

[English](README.en.md) · [OneFeedAPI](README.md)

先搜索一页并展示标题与链接。选定笔记后，再按需要读取详情或一级评论。若只需要读者问题，就省去详情请求。下一页沿用同一笔记和排序。

<!-- task-install -->

## 逐图保留文字出处

[查看技能说明](https://github.com/onefeedapi/skills/tree/main/rednote-image-ocr)

```sh
npx skills add onefeedapi/skills --skill rednote-image-ocr
```

仅整理已提取的文字。图 1 写原价 99，图 2 写会员价 79，图 3 无文字。逐图保留出处和适用条件。

<!-- /task-install -->

## 示例与结果核对

在仓库根目录运行。
```sh
node --test server.test.mjs
```
用 [Cursor 配置](cursor.json) 填入本地脚本绝对路径，重启后先 inspect。search 接收 query，note 和 comments 接收笔记 URL。
```json
{
  "search": {
    "data": {
      "items": [
        {
          "id": "n1",
          "title": "露营清单"
        }
      ]
    }
  },
  "note": {
    "data": {
      "item": {
        "id": "n1",
        "title": "露营清单"
      }
    }
  },
  "comments": {
    "data": {
      "items": [
        {
          "id": "c1",
          "text": "防雨吗？"
        }
      ]
    }
  }
}
```

## 相关接口与参数

- [小红书笔记搜索](https://onefeedapi.com/zh/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_zh)
- [小红书笔记详情](https://onefeedapi.com/zh/apis/xiaohongshu/notes/get/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_zh)
- [小红书笔记评论](https://onefeedapi.com/zh/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=guide_zh&capability=xiaohongshu.notes.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=guide_zh)
