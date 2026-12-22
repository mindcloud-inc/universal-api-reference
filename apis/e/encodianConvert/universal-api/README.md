# <img src="https://images.mindcloud.co/apps/icons/encodian_1777477336490.jpeg" alt="Encodian - Convert logo" width="28" height="28"> Encodian - Convert: Universal API

Encodian Flowr Convert provides file and data conversion actions for documents, PDFs, images, HTML, JSON, email, CAD, and Microsoft Office formats.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encodianConvert/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.encodian.com/product/flowr/
- **Vendor API docs:** https://support.encodian.com/hc/en-gb/articles/22002408782108-Encodian-Convert-Connector

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get an Operation Status](actions/conversion-get-operation-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianConvert/actions/conversion-get-operation-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "operationId": "string"
  }
}'
```

## Actions (24)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get an Operation Status](actions/conversion-get-operation-status.md) | read | Retrieves an operation status from Encodian - Convert. |
| [Convert - CAD](actions/convert-cad.md) | create | Creates a converted file from a CAD file in Encodian - Convert. |
| [Convert - Email](actions/convert-email.md) | create | Creates a PDF file from an email and attachments in Encodian - Convert. |
| [Convert - Excel](actions/convert-excel.md) | create | Creates a converted file from an Excel document in Encodian - Convert. |
| [Convert - File to PDF](actions/convert-file-to-pdf.md) | create | Creates a PDF file from another file in Encodian - Convert. |
| [Convert - HEIC to PDF](actions/convert-heic-to-pdf.md) | create | Creates a PDF file from a HEIC image in Encodian - Convert. |
| [Convert - HTML to Image](actions/convert-html-to-image.md) | create | Creates an image file from HTML or a web URL in Encodian - Convert. |
| [Convert - HTML to PDF](actions/convert-html-to-pdf.md) | create | Creates a PDF file from HTML or a web URL in Encodian - Convert. |
| [Convert - HTML to PDF (V2)](actions/convert-html-to-pdf-v2.md) | create | Creates a PDF file from HTML or a web URL in Encodian - Convert. |
| [Convert - HTML to Word](actions/convert-html-to-word.md) | create | Creates a Word file from HTML or a web URL in Encodian - Convert. |
| [Convert - Image to PDF](actions/convert-image-to-pdf.md) | create | Creates a PDF file from an image in Encodian - Convert. |
| [Convert - JSON to Excel](actions/convert-json-to-excel.md) | create | Creates an Excel file from JSON in Encodian - Convert. |
| [Convert - PDF to Excel](actions/convert-pdf-to-excel.md) | create | Creates an Excel file from a PDF in Encodian - Convert. |
| [Convert - PDF to Images](actions/convert-pdf-to-images.md) | create | Creates image files from a PDF in Encodian - Convert. |
| [Convert - PDF to JPG](actions/convert-pdf-to-jpg.md) | create | Creates a JPG file from a PDF in Encodian - Convert. |
| [Convert - PDF to PDFA](actions/convert-pdf-to-pdfa.md) | create | Creates a PDF/A file from a PDF in Encodian - Convert. |
| [Convert - PDF to PNG](actions/convert-pdf-to-png.md) | create | Creates a PNG file from a PDF in Encodian - Convert. |
| [Convert - PDF to TIFF](actions/convert-pdf-to-tiff.md) | create | Creates a TIFF file from a PDF in Encodian - Convert. |
| [Convert - PDF to Word](actions/convert-pdf-to-word.md) | create | Creates a Word file from a PDF in Encodian - Convert. |
| [Convert - PowerPoint](actions/convert-power-point.md) | create | Creates a converted file from a PowerPoint document in Encodian - Convert. |
| [Convert - Text to PDF](actions/convert-text-to-pdf.md) | create | Creates a PDF file from text in Encodian - Convert. |
| [Convert - Visio](actions/convert-visio.md) | create | Creates a converted file from a Visio document in Encodian - Convert. |
| [Convert - Word](actions/convert-word.md) | create | Creates a converted file from a Word document in Encodian - Convert. |
| [Convert - Word to PDF Form](actions/convert-word-to-pdf-form.md) | create | Creates a PDF form from a Word document in Encodian - Convert. |

