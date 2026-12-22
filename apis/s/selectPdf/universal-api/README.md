# <img src="https://images.mindcloud.co/apps/icons/select-pdf_1776175791856.png" alt="SelectPdf logo" width="28" height="28"> SelectPdf: Universal API

SelectPdf provides cloud REST APIs to convert HTML to PDF, extract or search PDF text, merge PDFs, and inspect subscription usage.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/selectPdf/latest
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://selectpdf.com/
- **Vendor API docs:** https://selectpdf.com/html-to-pdf-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Usage](actions/get-api-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selectPdf/actions/get-api-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Convert HTML to PDF](actions/convert-html-to-pdf.md) | create |  |
| [Convert URL to PDF](actions/convert-url-to-pdf.md) | create |  |
| [Extract Text from PDF File](actions/extract-text-from-pdf-file.md) | read |  |
| [Extract Text from PDF URL](actions/extract-text-from-pdfurl.md) | read |  |
| [Get API Usage](actions/get-api-usage.md) | read |  |
| [Merge PDFs from URLs](actions/merge-pd-fs-from-ur-ls.md) | create |  |
| [Merge PDF Files](actions/merge-pdf-files.md) | create |  |
| [Search PDF File](actions/search-pdf-file.md) | read |  |
| [Search PDF URL](actions/search-pdfurl.md) | read |  |

