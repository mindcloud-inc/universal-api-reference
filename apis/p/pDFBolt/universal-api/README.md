# <img src="https://images.mindcloud.co/apps/icons/pdf-bolt_1775744962701.png" alt="PDFBolt logo" width="28" height="28"> PDFBolt: Universal API

Generate PDFs from URLs, HTML, and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDFBolt/latest
- **Category:** Content & Files / Storage
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pdfbolt.com
- **Vendor API docs:** https://pdfbolt.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFBolt/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Create PDF from HTML](actions/create-pdf-from-html.md) | create | Creates a PDF from HTML in PDFBolt. |
| [Create PDF from Template](actions/create-pdf-from-template.md) | create | Creates a PDF from a template in PDFBolt. |
| [Create PDF from URL](actions/create-pdf-from-url.md) | create | Creates a PDF from a URL in PDFBolt. |

### Pdf Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create PDF Link from HTML](actions/create-pdf-link-from-html.md) | create | Creates a PDF download link from HTML in PDFBolt. |
| [Create PDF Link from Template](actions/create-pdf-link-from-template.md) | create | Creates a PDF download link from a template in PDFBolt. |
| [Create PDF Link from URL](actions/create-pdf-link-from-url.md) | create | Creates a PDF download link from a URL in PDFBolt. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves usage details from PDFBolt. |

