# <img src="https://images.mindcloud.co/apps/icons/columns-ai_1776171941176.png" alt="Columns AI logo" width="28" height="28"> Columns AI: Universal API

Create, publish, and download Columns visualizations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/columnsAI/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://columns.ai
- **Vendor API docs:** https://github.com/varchar-io/vaas

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Visual Template](actions/get-visual-template.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/get-visual-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "U6tALuJ3cTdPFw"
  }
}'
```

## Actions (3)

### Graph

| Action | Operation | Description |
| --- | --- | --- |
| [Publish Graph](actions/publish-graph.md) | create | Publishes a graph to Columns AI. |

### Graph Image

| Action | Operation | Description |
| --- | --- | --- |
| [Download Graph Image](actions/download-graph-image.md) | read | Downloads a graph image from Columns AI by visual ID. |

### Visual Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Visual Template](actions/get-visual-template.md) | read | Retrieves a visual template from Columns AI by visual ID. |

