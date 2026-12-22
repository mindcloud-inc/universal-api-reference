# <img src="https://images.mindcloud.co/apps/icons/web-scraping-ai_1774023475674.png" alt="WebScraping.AI logo" width="28" height="28"> WebScraping.AI: Universal API

Extract website HTML, text, and structured data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webScrapingAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webscraping.ai
- **Vendor API docs:** https://webscraping.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Page HTML](actions/get-page-html.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webScrapingAI/actions/get-page-html/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Page Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Ask Questions About a Page](actions/ask-questions-about-a-page.md) | read |  |

### Page Html

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page HTML](actions/get-page-html.md) | read |  |

### Page Text

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Text](actions/get-page-text.md) | read |  |

### Selected Html

| Action | Operation | Description |
| --- | --- | --- |
| [Get Selected HTML](actions/get-selected-html.md) | read |  |

### Selected Html Fragments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Selected HTML For Multiple Selectors](actions/get-selected-html-for-multiple-selectors.md) | read |  |

### Structured Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Structured Fields](actions/extract-structured-fields.md) | read |  |

