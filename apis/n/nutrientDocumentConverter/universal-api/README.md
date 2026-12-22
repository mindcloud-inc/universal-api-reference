# <img src="https://images.mindcloud.co/apps/icons/favicon-www-nutrient-io-48x48_1777547080136.png" alt="Nutrient Document Converter logo" width="28" height="28"> Nutrient Document Converter: Universal API

Convert, generate, OCR, watermark, secure, archive, and render documents with Nutrient DWS Processor APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nutrientDocumentConverter/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nutrient.io/
- **Vendor API docs:** https://www.nutrient.io/guides/dws-processor/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Convert Markdown to PDF](actions/convert-markdown-to-pdf.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/convert-markdown-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "markdown": "# Hello from Nutrient\\n\\nThis PDF was generated from Markdown."
  }
}'
```

## Actions (12)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Markdown to PDF](actions/convert-markdown-to-pdf.md) | read | Converts Markdown to PDF in Nutrient. |
| [Convert Remote Document to Image](actions/convert-remote-document-to-image.md) | read | Converts a remote document to images in Nutrient. |
| [Convert Remote Document to PDF](actions/convert-remote-document-to-pdf.md) | read | Converts a remote document to PDF in Nutrient. |
| [Convert Remote Image to PDF](actions/convert-remote-image-to-pdf.md) | read | Converts a remote image to PDF in Nutrient. |
| [Convert Remote PDF to Image](actions/convert-remote-pdf-to-image.md) | read | Converts a remote PDF to images in Nutrient. |
| [Convert Remote PDF to PDF/A](actions/convert-remote-pdf-to-pdfa.md) | read | Converts a remote PDF to PDF/A in Nutrient. |
| [Flatten Remote PDF](actions/flatten-remote-pdf.md) | read | Flattens a remote PDF in Nutrient. |
| [Generate PDF from Remote HTML](actions/generate-pdf-from-remote-html.md) | read | Generates a PDF from remote HTML in Nutrient. |
| [OCR Remote Document](actions/ocr-remote-document.md) | read | Applies OCR to a remote document in Nutrient. |
| [Protect Remote PDF](actions/protect-remote-pdf.md) | read | Protects a remote PDF in Nutrient. |
| [Run Build Instructions](actions/run-build-instructions.md) | read | Builds a document from custom instructions in Nutrient. |
| [Watermark Remote PDF](actions/watermark-remote-pdf.md) | read | Adds a watermark to a remote PDF in Nutrient. |

