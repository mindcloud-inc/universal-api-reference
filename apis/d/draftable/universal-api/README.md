# <img src="https://images.mindcloud.co/apps/icons/draftable-icon_1775831074390.png" alt="Draftable logo" width="28" height="28"> Draftable: Universal API

Compare documents and export review-ready PDFs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/draftable/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://draftable.com
- **Vendor API docs:** https://api.draftable.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Comparisons](actions/list-comparisons.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/draftable/actions/list-comparisons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comparison](actions/create-comparison.md) | create | Creates a document comparison in Draftable. |
| [Delete Comparison](actions/delete-comparison.md) | delete | Deletes a document comparison from Draftable. |
| [Get Comparison](actions/get-comparison.md) | read | Retrieves a document comparison from Draftable. |
| [List Comparisons](actions/list-comparisons.md) | read | Retrieves your document comparisons from Draftable. |

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Export Comparison as PDF](actions/export-comparison-as-pdf.md) | create | Creates a PDF export job in Draftable. |
| [Get Export](actions/get-export.md) | read | Retrieves a comparison export job from Draftable. |

