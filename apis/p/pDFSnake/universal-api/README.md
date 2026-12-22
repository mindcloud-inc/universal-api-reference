# <img src="https://images.mindcloud.co/apps/icons/pdf-snake-icon-192_1775840378138.png" alt="PDF Snake logo" width="28" height="28"> PDF Snake: Universal API

Impose PDF, PNG, and JPEG files into booklets, business cards, and other print layouts through the PDF Snake Web API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDFSnake/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pdfsnake.com/
- **Vendor API docs:** https://www.pdfsnake.com/tutorials/web-api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Byte Balance](actions/get-byte-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFSnake/actions/get-byte-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Byte Balance](actions/get-byte-balance.md) | read | Retrieves your current byte balance from PDF Snake. |

### Imposed File

| Action | Operation | Description |
| --- | --- | --- |
| [Impose Document](actions/impose-document.md) | create | Creates an imposed document from uploaded files in PDF Snake. |

