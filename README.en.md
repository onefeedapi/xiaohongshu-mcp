# Search RedNote notes and read comments over MCP

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

Ask for titles and links from one search page. Choose one note, then fetch either details or top-level comments. Skip the detail call when the task only needs reader questions. Keep the same note and ordering when paging.

<!-- task-install -->

## Preserve image references

[Review instructions](https://github.com/onefeedapi/skills/tree/main/rednote-image-ocr)

```sh
npx skills add onefeedapi/skills --skill rednote-image-ocr
```

Use saved OCR text. Image 1 says 99, image 2 says 79 for members and image 3 has no text. Preserve each image number and the membership condition.

<!-- /task-install -->

## Try the example and check the result

Run from the repository root.
```sh
node --test server.test.mjs
```
Set the absolute script path in the [Cursor configuration](cursor.json) and restart. Inspect first. Use query for search and the selected URL for note and comments.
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

## Endpoint reference

- [Xiaohongshu note search](https://onefeedapi.com/apis/xiaohongshu/notes/search/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_en)
- [Xiaohongshu note detail](https://onefeedapi.com/apis/xiaohongshu/notes/get/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_en)
- [Xiaohongshu note comments](https://onefeedapi.com/apis/xiaohongshu/notes/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=guide_en&capability=xiaohongshu.notes.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=xiaohongshu-mcp&utm_content=guide_en)
