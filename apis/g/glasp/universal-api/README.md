# <img src="https://images.mindcloud.co/apps/icons/glasp_1774987668325.png" alt="Glasp logo" width="28" height="28"> Glasp: Universal API

Collect, organize, and share highlights and notes from the web and PDFs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/glasp/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://glasp.co/
- **Vendor API docs:** https://glasp.co/docs/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Export Highlights](actions/export-highlights.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/glasp/actions/export-highlights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Highlights](actions/create-highlights.md) | create | Creates new highlights in your Glasp account. |
| [Delete Highlight](actions/delete-highlight.md) | delete | Deletes a Glasp highlight or all highlights in a document. |
| [Export Highlights](actions/export-highlights.md) | read | Retrieves your Glasp highlights with optional filtering and pagination. |
| [Update Highlight](actions/update-highlight.md) | update | Updates an existing highlight in Glasp. |

