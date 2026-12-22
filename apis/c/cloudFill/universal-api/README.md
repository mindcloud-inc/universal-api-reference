# <img src="https://images.mindcloud.co/apps/icons/cloud-fill_1776173128941.png" alt="CloudFill logo" width="28" height="28"> CloudFill: Universal API

Generate PDFs and inspect template metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudFill/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cloudfill.io
- **Vendor API docs:** https://www.cloudfill.io/help/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List PDFs](actions/list-pdfs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudFill/actions/list-pdfs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Generate PDF](actions/generate-pdf.md) | create | Generates a PDF from a CloudFill template. |
| [Get PDF Details](actions/get-pdf-details.md) | read | Retrieves PDF metadata and field details from CloudFill. |
| [List PDFs](actions/list-pdfs.md) | read | Retrieves available PDFs from your CloudFill account. |

