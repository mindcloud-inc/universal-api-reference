# <img src="https://images.mindcloud.co/apps/icons/cloro-logo_1778082884690.png" alt="Cloro logo" width="28" height="28"> Cloro: Universal API

Extract AI and search results into structured data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloro/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloro.dev
- **Vendor API docs:** https://docs.cloro.dev

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Countries](actions/list-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloro/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Async Queue Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Status](actions/get-async-status.md) | read |  |

### Async Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Async Task](actions/create-async-task.md) | create |  |
| [Get Task Status](actions/get-task-status.md) | read |  |

### Async Task Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Tasks](actions/create-batch-tasks.md) | create |  |

### Chatgpt Response

| Action | Operation | Description |
| --- | --- | --- |
| [Extract ChatGPT](actions/extract-chatgpt.md) | create |  |

### Copilot Response

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Microsoft Copilot](actions/extract-microsoft-copilot.md) | create |  |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read |  |

### Gemini Response

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Google Gemini](actions/extract-google-gemini.md) | create |  |

### Google Ai Mode Response

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Google AI Mode](actions/extract-google-ai-mode.md) | create |  |

### Google Ai Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Google AI Overview](actions/extract-google-ai-overview.md) | create |  |

### Google News Result

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Google News](actions/extract-google-news.md) | create |  |

### Google Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Google Search](actions/extract-google-search.md) | create |  |

### Grok Response

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Grok](actions/extract-grok.md) | create |  |

### Perplexity Response

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Perplexity](actions/extract-perplexity.md) | create |  |

