# <img src="https://images.mindcloud.co/apps/icons/com-idp_1776454033430.png" alt="ComIDP logo" width="28" height="28"> ComIDP: Universal API

ComIDP is ComPDF's document processing API for conversion, editing, OCR, and document AI workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/comIDP/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.compdf.com/product/comidp/
- **Vendor API docs:** https://api.compdf.com/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Asset Details](actions/get-asset-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/comIDP/actions/get-asset-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset Details](actions/get-asset-details.md) | read | Retrieves processed asset details from ComIDP. |

### Conversion Job

| Action | Operation | Description |
| --- | --- | --- |
| [CSV to PDF](actions/csv-to-pdf.md) | create | Creates a ComIDP job to convert a CSV file to PDF. |
| [Excel to PDF](actions/excel-to-pdf.md) | create | Creates a ComIDP job to convert an Excel workbook to PDF. |
| [HTML to PDF](actions/html-to-pdf.md) | create | Creates a ComIDP job to convert HTML content to PDF. |
| [Image to Excel](actions/image-to-excel.md) | create | Creates a ComIDP job to convert an image to an Excel workbook. |
| [Image to PPT](actions/image-to-ppt.md) | create | Creates a ComIDP job to convert an image to PowerPoint. |
| [Image to TXT](actions/image-to-txt.md) | create | Creates a ComIDP job to convert an image to plain text. |
| [Image to Word](actions/image-to-word.md) | create | Creates a ComIDP job to convert an image to a Word document. |
| [PDF to CSV](actions/pdf-to-csv.md) | create | Creates a ComIDP job to convert a PDF to CSV. |
| [PDF to Excel](actions/pdf-to-excel.md) | create | Creates a ComIDP job to convert a PDF to Excel. |
| [PDF to HTML](actions/pdf-to-html.md) | create | Creates a ComIDP job to convert a PDF to HTML. |
| [PDF to Image](actions/pdf-to-image.md) | create | Creates a ComIDP job to convert a PDF to images. |
| [PDF to JSON](actions/pdf-to-json.md) | create | Creates a ComIDP job to convert a PDF to JSON. |
| [PDF to Markdown](actions/pdf-to-markdown.md) | create | Creates a ComIDP job to convert a PDF to Markdown. |
| [PDF to PPT](actions/pdf-to-ppt.md) | create | Creates a ComIDP job to convert a PDF to PowerPoint. |
| [PDF to RTF](actions/pdf-to-rtf.md) | create | Creates a ComIDP job to convert a PDF to RTF. |
| [PDF to TXT](actions/pdf-to-txt.md) | create | Creates a ComIDP job to convert a PDF to plain text. |
| [PDF to Word](actions/pdf-to-word.md) | create | Creates a ComIDP job to convert a PDF to Word. |
| [PNG to PDF](actions/png-to-pdf.md) | create | Creates a ComIDP job to convert a PNG image to PDF. |
| [PPT to PDF](actions/ppt-to-pdf.md) | create | Creates a ComIDP job to convert a PowerPoint presentation to PDF. |
| [RTF to PDF](actions/rtf-to-pdf.md) | create | Creates a ComIDP job to convert an RTF file to PDF. |
| [TXT to PDF](actions/txt-to-pdf.md) | create | Creates a ComIDP job to convert a text file to PDF. |
| [Word to PDF](actions/word-to-pdf.md) | create | Creates a ComIDP job to convert a Word document to PDF. |

### Document Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Document Extraction](actions/document-extraction.md) | create | Creates a ComIDP job to extract structured data from documents. |

### Document Parsing Job

| Action | Operation | Description |
| --- | --- | --- |
| [Document Parsing](actions/document-parsing.md) | create | Creates a ComIDP job to parse document content. |

### Image Correction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Image Distortion Correction](actions/image-distortion-correction.md) | create | Creates a ComIDP job to correct image distortion. |

### Image Enhancement Job

| Action | Operation | Description |
| --- | --- | --- |
| [Image Enhancement](actions/image-enhancement.md) | create | Creates a ComIDP job to enhance document images. |

### Stamp Detection Job

| Action | Operation | Description |
| --- | --- | --- |
| [Stamp Detection](actions/stamp-detection.md) | create | Creates a ComIDP job to detect stamps in documents. |

### Table Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Table Extraction](actions/table-extraction.md) | create | Creates a ComIDP job to extract tables from documents. |

### Text Extraction Job

| Action | Operation | Description |
| --- | --- | --- |
| [Text Extraction](actions/text-extraction.md) | create | Creates a ComIDP job to extract text from documents. |

