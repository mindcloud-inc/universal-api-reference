# ComPDFKit PDF Converter: Universal API

Convert PDFs to and from Office, image, text, HTML, CSV, JSON, and Markdown formats with ComPDFKit Cloud conversion APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/comPDFKitPDFConverter/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.compdf.com/
- **Vendor API docs:** https://api.compdf.com/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Asset Details](actions/get-asset-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/comPDFKitPDFConverter/actions/get-asset-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset Details](actions/get-asset-details.md) | read | Retrieves processed asset details from ComPDFKit PDF Converter. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Dewarp Document](actions/dewarp-document.md) | create | Creates a dewarped document from an uploaded file. |
| [Document Extract](actions/document-extract.md) | create | Creates document extraction output from an uploaded file. |
| [Layout Analysis](actions/layout-analysis.md) | create | Creates layout analysis output from a document. |
| [Magic Color](actions/magic-color.md) | create | Creates a color-enhanced document from an uploaded file. |
| [OCR Document](actions/ocr-document.md) | create | Creates OCR output from a document file. |
| [Stamp Detection](actions/stamp-detection.md) | create | Creates stamp detection output from a document. |
| [Table Recognition](actions/table-recognition.md) | create | Creates table recognition output from a document. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [PDF Compress](actions/pdf-compress.md) | create | Creates a compressed PDF from an uploaded file. |
| [PDF Content Compare](actions/pdf-content-compare.md) | create | Creates a content comparison for two PDFs. |
| [PDF Cover Compare](actions/pdf-cover-compare.md) | create | Creates a cover comparison for two PDFs. |
| [PDF Delete Pages](actions/pdf-delete-pages.md) | create | Creates a PDF with selected pages deleted. |
| [PDF Extract Pages](actions/pdf-extract-pages.md) | create | Creates a PDF with selected pages extracted. |
| [PDF Insert Pages](actions/pdf-insert-pages.md) | create | Creates a PDF with inserted pages. |
| [PDF Merge](actions/pdf-merge.md) | create | Creates a merged PDF from multiple files. |
| [PDF Rotate Pages](actions/pdf-rotate-pages.md) | create | Creates a PDF with rotated pages. |
| [PDF Split](actions/pdf-split.md) | create | Creates split PDF files from a PDF. |
| [PDF to CSV](actions/pdf-to-csv.md) | create | Creates a CSV file from a PDF. |
| [PDF to DOCX](actions/pdf-to-docx.md) | create | Creates a DOCX file from a PDF. |
| [PDF to Editable PDF](actions/pdf-to-editable.md) | create | Creates an editable PDF from a PDF. |
| [PDF to HTML](actions/pdf-to-html.md) | create | Creates an HTML file from a PDF. |
| [PDF to JPG](actions/pdf-to-jpg.md) | create | Creates JPG images from a PDF. |
| [PDF to JSON](actions/pdf-to-json.md) | create | Creates a JSON file from a PDF. |
| [PDF to Markdown](actions/pdf-to-markdown.md) | create | Creates a Markdown file from a PDF. |
| [PDF to PNG](actions/pdf-to-png.md) | create | Creates PNG images from a PDF. |
| [PDF to PPTX](actions/pdf-to-pptx.md) | create | Creates a PPTX file from a PDF. |
| [PDF to RTF](actions/pdf-to-rtf.md) | create | Creates an RTF file from a PDF. |
| [PDF to TXT](actions/pdf-to-txt.md) | create | Creates a TXT file from a PDF. |
| [PDF to XLSX](actions/pdf-to-xlsx.md) | create | Creates an XLSX file from a PDF. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported PDF Tools](actions/list-supported-pdf-tools.md) | read | Retrieves supported PDF tools from ComPDFKit PDF Converter. |

