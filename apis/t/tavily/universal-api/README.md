# <img src="https://images.mindcloud.co/apps/icons/tavily_1773934419902.png" alt="Tavily logo" width="28" height="28"> Tavily: Universal API

Search, extract, crawl, map, and research web content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tavily/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tavily.com
- **Vendor API docs:** https://docs.tavily.com/documentation/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Web](actions/search-web.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tavily/actions/search-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (7)

### Content Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Content](actions/extract-content.md) | read | Retrieves web page content from URLs with Tavily. |

### Research Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Research Task](actions/create-research-task.md) | create | Creates a research task in Tavily. |
| [Get Research Task Status](actions/get-research-task-status.md) | read | Retrieves Tavily research task status and results by request ID. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Web](actions/search-web.md) | read | Finds web search results in Tavily by query. |

### Site Crawl

| Action | Operation | Description |
| --- | --- | --- |
| [Crawl Site](actions/crawl-site.md) | read | Crawls a website from a base URL with Tavily. |

### Site Map

| Action | Operation | Description |
| --- | --- | --- |
| [Map Site](actions/map-site.md) | read | Maps a website from a base URL with Tavily. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves API key and account usage details from Tavily. |

