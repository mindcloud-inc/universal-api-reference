# <img src="https://images.mindcloud.co/apps/icons/peekalink_1775829106546.png" alt="Peekalink logo" width="28" height="28"> Peekalink: Universal API

Generate enriched link previews and metadata for URLs using Peekalink's Link Preview API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peekalink/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.peekalink.io/
- **Vendor API docs:** https://docs.peekalink.io/quickstart

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get a Link Preview](actions/get-link-preview.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peekalink/actions/get-link-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link": "https://www.peekalink.io/"
  }
}'
```

## Actions (1)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Link Preview](actions/get-link-preview.md) | read | Retrieves a link preview from Peekalink. |

