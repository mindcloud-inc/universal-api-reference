# <img src="https://images.mindcloud.co/apps/icons/text-to-pdf-icon_1776707581673.png" alt="Text to pdf logo" width="28" height="28"> Text to pdf: Universal API

Convert text and Markdown into PDF files, and manage temporary Text to PDF conversion jobs and files through Composio.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/textToPdf/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://composio.dev/toolkits/text_to_pdf
- **Vendor API docs:** https://docs.composio.dev/toolkits/text_to_pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download File](actions/download-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/download-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "arguments": {},
    "arguments.fileId": "string"
  }
}'
```

## Actions (6)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Text to PDF](actions/convert-text-to-pdf.md) | create | Creates a PDF document from text in Text to PDF. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Text to PDF by file ID. |
| [Download File](actions/download-file.md) | read | Retrieves a file from Text to PDF by file ID. |
| [Upload File to ConvertAPI](actions/upload-file-to-convert-api.md) | create | Uploads a file to Text to PDF for later conversion. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Async Job](actions/delete-async-job.md) | delete | Deletes an asynchronous job from Text to PDF. |
| [Start Async Conversion](actions/start-async-conversion.md) | create | Starts an asynchronous file conversion job in Text to PDF. |

