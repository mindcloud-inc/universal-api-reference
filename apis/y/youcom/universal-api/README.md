# <img src="https://images.mindcloud.co/apps/icons/youcom_1774984884072.png" alt="You.com logo" width="28" height="28"> You.com: Universal API

Search the web, extract content, and run AI agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/youcom/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://you.com
- **Vendor API docs:** https://docs.you.com/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search](actions/search.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youcom/actions/search/run" \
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

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Search Images](actions/search-images.md) | read | Retrieves image search results from You.com. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Ask Advanced Agent](actions/ask-advanced-agent.md) | read | Retrieves an advanced agent response from You.com. |
| [Ask Express Agent](actions/ask-express-agent.md) | read | Retrieves an express agent response from You.com. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contents](actions/get-contents.md) | read | Retrieves page contents from You.com. |
| [Get Live News](actions/get-live-news.md) | read | Retrieves live news results from You.com. |
| [Search](actions/search.md) | read | Retrieves search results from You.com. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Research](actions/research.md) | read | Retrieves a research report from You.com. |

