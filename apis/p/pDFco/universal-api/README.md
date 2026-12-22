# <img src="https://images.mindcloud.co/apps/icons/pdf-co_1772661583423.png" alt="PDF.co logo" width="28" height="28"> PDF.co: Universal API

Convert PDFs, extract data, merge files, and generate barcodes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDFco/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pdf.co
- **Vendor API docs:** https://docs.pdf.co/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Background Job Status](actions/check-background-job-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/check-background-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobid": "string"
  }
}'
```

## Actions (34)

### Account Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves account balance information from PDF.co. |

### Background Job

| Action | Operation | Description |
| --- | --- | --- |
| [Check Background Job Status](actions/check-background-job-status.md) | read | Retrieves a background job status from PDF.co. |

### Converted Json File

| Action | Operation | Description |
| --- | --- | --- |
| [PDF to JSON](actions/pdf-to-json.md) | create | Creates JSON data from a PDF in PDF.co. |

### Converted Text File

| Action | Operation | Description |
| --- | --- | --- |
| [PDF to Text](actions/pdf-to-text.md) | create | Creates text from a PDF in PDF.co. |

### Merged Pdf File

| Action | Operation | Description |
| --- | --- | --- |
| [Merge PDF](actions/merge-pdf.md) | create | Creates a merged PDF in PDF.co. |

### Ocr Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Make PDF Text Searchable](actions/make-pdf-text-searchable.md) | update | Makes a PDF text searchable in PDF.co. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Content to PDF](actions/add-content-to-pdf.md) | update | Adds content to a PDF in PDF.co. |
| [Classify Document](actions/classify-document.md) | read | Classifies a document in PDF.co. |
| [Convert HTML to PDF](actions/convert-html-to-pdf.md) | create | Creates a PDF from HTML in PDF.co. |
| [Excel to CSV](actions/excel-to-csv.md) | create | Creates a CSV file from Excel in PDF.co. |
| [Excel to PDF](actions/excel-to-pdf.md) | create | Creates a PDF from Excel in PDF.co. |
| [Generate Barcodes](actions/generate-barcodes.md) | create | Creates barcodes in PDF.co. |
| [List All Templates](actions/list-all-templates.md) | read | Retrieves document parser templates from PDF.co. |
| [Parse Invoice with AI](actions/parse-invoice-with-ai.md) | read | Parses an invoice with AI in PDF.co. |
| [PDF to JSON with AI](actions/pdf-to-json-with-ai.md) | read | Converts a PDF to JSON with AI in PDF.co. |
| [Read Barcodes](actions/read-barcodes.md) | read | Reads barcodes from a file in PDF.co. |

### Parsed Document

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Document](actions/parse-document.md) | create | Parses a document with PDF.co templates. |

### Pdf Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [PDF to CSV](actions/pdf-to-csv.md) | read | Converts a PDF to CSV in PDF.co. |
| [PDF to HTML](actions/pdf-to-html.md) | read | Converts a PDF to HTML in PDF.co. |
| [PDF to JPG](actions/pdf-to-jpg.md) | read | Converts a PDF to JPG in PDF.co. |
| [PDF to PNG](actions/pdf-to-png.md) | read | Converts a PDF to PNG in PDF.co. |
| [PDF to XLSX](actions/pdf-to-xlsx.md) | read | Converts a PDF to XLSX in PDF.co. |

### Pdf Document

| Action | Operation | Description |
| --- | --- | --- |
| [Compress PDF](actions/compress-pdf.md) | update | Compresses a PDF in PDF.co. |

### Pdf Form Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDF Form Fields Info](actions/get-pdf-form-fields-info.md) | read | Retrieves PDF form field info from PDF.co. |

### Pdf Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDF Info](actions/get-pdf-info.md) | read | Retrieves PDF info from PDF.co. |

### Pdf Page Editing

| Action | Operation | Description |
| --- | --- | --- |
| [PDF Delete Pages](actions/pdf-delete-pages.md) | update | Deletes pages from a PDF in PDF.co. |
| [Rotate Selected Pages](actions/rotate-selected-pages.md) | update | Rotates selected PDF pages in PDF.co. |

### Pdf Security

| Action | Operation | Description |
| --- | --- | --- |
| [Add Password to PDF](actions/add-password-to-pdf.md) | update | Adds a password to a PDF in PDF.co. |
| [Remove Password from PDF](actions/remove-password-from-pdf.md) | update | Removes a password from a PDF in PDF.co. |

### Pdf Text Search

| Action | Operation | Description |
| --- | --- | --- |
| [Find Text in PDF](actions/find-text-in-pdf.md) | read | Finds text in a PDF in PDF.co. |

### Split Pdf Output

| Action | Operation | Description |
| --- | --- | --- |
| [Split PDF](actions/split-pdf.md) | create | Creates split PDF files in PDF.co. |

### Temporary File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Temporary File](actions/delete-temporary-file.md) | delete | Deletes a temporary file from PDF.co. |

### Uploaded File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File from URL](actions/upload-file-from-url.md) | create | Uploads a file from a URL to PDF.co. |
| [Upload File Using Base64](actions/upload-file-using-base64.md) | create | Uploads a file from Base64 to PDF.co. |

