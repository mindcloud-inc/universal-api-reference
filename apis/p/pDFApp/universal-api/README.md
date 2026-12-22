# <img src="https://images.mindcloud.co/apps/icons/p-dfapp_1773860802937.png" alt="PDF-app logo" width="28" height="28"> PDF-app: Universal API

Convert, extract, and automate PDF and document workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDFApp/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pdf-app.net/
- **Vendor API docs:** https://pdf-app.net/apidocumentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Analyze File With AI](actions/analyze-file-with-ai.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/analyze-file-with-ai/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Ai Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze File With AI](actions/analyze-file-with-ai.md) | read | Retrieves AI analysis from a file in PDF-app. |

### Ai Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate AI Image](actions/generate-ai-image.md) | create | Creates an AI-generated image in PDF-app. |

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Text To Speech](actions/convert-text-to-speech.md) | create | Creates speech audio from text in PDF-app. |

### Docx

| Action | Operation | Description |
| --- | --- | --- |
| [Convert PDF To DOCX](actions/convert-pdf-to-docx.md) | create | Creates a DOCX file from a PDF in PDF-app. |

### Extraction Result

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data From PDF](actions/extract-data-from-pdf.md) | read | Retrieves extracted data from a PDF in PDF-app. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Add Watermark](actions/add-watermark.md) | update | Updates a PDF with a watermark in PDF-app. |
| [Encrypt File](actions/encrypt-file.md) | update | Updates a file with password encryption in PDF-app. |

### Html

| Action | Operation | Description |
| --- | --- | --- |
| [Convert PDF To HTML](actions/convert-pdf-to-html.md) | create | Creates HTML from a PDF in PDF-app. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Convert PDF To Images](actions/convert-pdf-to-images.md) | create | Creates image files from a PDF in PDF-app. |
| [Create QR Code Or Barcode](actions/create-qr-code-or-barcode.md) | create | Creates a QR code or barcode in PDF-app. |

### Job Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Result](actions/get-job-result.md) | read | Retrieves an async job result from PDF-app. |

### Ocr Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run OCR](actions/run-ocr.md) | read | Retrieves OCR text from a file in PDF-app. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Compress PDF](actions/compress-pdf.md) | create | Creates a compressed PDF in PDF-app. |
| [Convert DOCX To PDF](actions/convert-docx-to-pdf.md) | create | Creates a PDF from a DOCX file in PDF-app. |
| [Convert Images To PDF](actions/convert-images-to-pdf.md) | create | Creates a PDF from image files in PDF-app. |
| [Create PDF From HTML](actions/create-pdf-from-html.md) | create | Creates a PDF from HTML in PDF-app. |
| [Edit PDF](actions/edit-pdf.md) | update | Updates a PDF with edits in PDF-app. |
| [Merge PDFs](actions/merge-pd-fs.md) | create | Creates a merged PDF in PDF-app. |
| [Outline PDF Text](actions/outline-pdf-text.md) | update | Updates a PDF by outlining its text in PDF-app. |
| [Split PDF](actions/split-pdf.md) | create | Creates split PDF files in PDF-app. |
| [Update PDF Password](actions/update-pdf-password.md) | update | Updates a PDF password in PDF-app. |

### Structured Data

| Action | Operation | Description |
| --- | --- | --- |
| [Extract PDF To Structured Data](actions/extract-pdf-to-structured-data.md) | read | Retrieves structured data from a PDF in PDF-app. |

### Temporary File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Temp File](actions/upload-temp-file.md) | create | Creates temporary file URLs in PDF-app. |

