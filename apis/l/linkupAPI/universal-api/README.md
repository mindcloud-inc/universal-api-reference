# <img src="https://images.mindcloud.co/apps/icons/linkup-api_1774878925426.png" alt="LinkupAPI logo" width="28" height="28"> LinkupAPI: Universal API

Search the web, fetch pages, and run research with Linkup

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkupAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.linkup.so
- **Vendor API docs:** https://docs.linkup.so/pages/documentation/get-started/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits Balance](actions/get-credits-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/get-credits-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits Balance](actions/get-credits-balance.md) | read | Retrieves your current credits balance from LinkupAPI. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Page](actions/fetch-page.md) | read | Retrieves a single webpage by URL from LinkupAPI. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Research Task](actions/create-research-task.md) | create | Creates a new research task in LinkupAPI. |
| [Get Research Task](actions/get-research-task.md) | read | Retrieves research task details from LinkupAPI. |
| [List Research Tasks](actions/list-research-tasks.md) | read | Retrieves a list of research tasks from LinkupAPI. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Response](actions/generate-response.md) | read | Generates an OpenAI-style response through LinkupAPI. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds web content in LinkupAPI by query. |

