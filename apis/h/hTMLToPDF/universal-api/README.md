# <img src="https://images.mindcloud.co/apps/icons/icon_1781898994556.png" alt="HTML to PDF logo" width="28" height="28"> HTML to PDF: Universal API

Convert HTML content or a public URL into PDF documents with the official HTML to PDF API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hTMLToPDF/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.htmltopdfapi.co/
- **Vendor API docs:** https://platform.htmltopdfapi.co/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key](actions/validate-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTMLToPDF/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Generate PDF from HTML](actions/generate-pdf-from-html.md) | create |  |
| [Generate PDF from URL](actions/generate-pdf-from-url.md) | create |  |

