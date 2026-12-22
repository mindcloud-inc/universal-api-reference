# <img src="https://images.mindcloud.co/apps/icons/p-df4me-connect_1777575604952.png" alt="PDF4me Connect logo" width="28" height="28"> PDF4me Connect: Universal API

Run PDF4me document conversion, OCR, metadata extraction, generation, and PDF processing workflows from the PDF4me API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDF4meConnect/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.pdf4me.com/
- **Vendor API docs:** https://docs.pdf4me.com/pdf4me-api/getting-started/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Credentials](actions/validate-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDF4meConnect/actions/validate-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Credentials](actions/validate-credentials.md) | read |  |

