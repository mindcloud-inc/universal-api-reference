# <img src="https://images.mindcloud.co/apps/icons/pdfai_1774989625434.png" alt="PDF API Hub logo" width="28" height="28"> PDF API Hub: Universal API

Fill PDFs, add images, and apply watermarks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDFAPIHub/latest
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.prefillpdf.com
- **Vendor API docs:** https://api.prefillpdf.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Extract Text From URL](actions/extract-text-from-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileUrl": "https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf"
  }
}'
```

## Actions (5)

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Extract CSV From File](actions/extract-csv-from-file.md) | read |  |
| [Extract Text From File](actions/extract-text-from-file.md) | read |  |
| [Extract Text From URL](actions/extract-text-from-url.md) | read |  |
| [Fill PDF](actions/fill-pdf.md) | create |  |
| [Watermark PDF](actions/watermark-pdf.md) | create |  |

