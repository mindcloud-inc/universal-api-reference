# <img src="https://images.mindcloud.co/apps/icons/favicon-learn-microsoft-com-48x48_1777641410814.png" alt="PDF Tools by Tachytelic logo" width="28" height="28"> PDF Tools by Tachytelic: Universal API

Free PDF utility actions for merging, splitting, extracting pages and text, optimizing file size, and managing PDF metadata through Tachytelic's public PDF Tools API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDFToolsByTachytelic/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tachytelic.net/pdf-tools-for-power-automate/
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/pdftoolsbytachytelic/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Extract PDF Pages](actions/extract-pdf-pages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/extract-pdf-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfFileContent": "Base64 PDF content",
    "pageRange": "1-3,7"
  }
}'
```

## Actions (7)

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Extract PDF Pages](actions/extract-pdf-pages.md) | read |  |
| [Extract Text from PDF](actions/extract-text-from-pdf.md) | read |  |
| [Get PDF Info](actions/get-pdf-info.md) | read |  |
| [Merge PDFs](actions/merge-pdfs.md) | read |  |
| [Optimize PDF](actions/optimize-pdf.md) | read |  |
| [Set PDF Metadata](actions/set-pdf-metadata.md) | read |  |
| [Split PDF](actions/split-pdf.md) | read |  |

