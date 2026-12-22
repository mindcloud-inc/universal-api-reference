# <img src="https://images.mindcloud.co/apps/icons/i-love-pdf_1773862528157.png" alt="iLovePDF logo" width="28" height="28"> iLovePDF: Universal API

Process PDFs, extract content, and manage digital signature requests

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iLovePDF/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ilovepdf.com
- **Vendor API docs:** https://www.iloveapi.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download Audit](actions/download-audit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iLovePDF/actions/download-audit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Audit](actions/download-audit.md) | read | Retrieves an audit file from iLovePDF. |
| [Download Original Files](actions/download-original-files.md) | read | Retrieves original files from an iLovePDF signature request. |
| [Download Output Files](actions/download-output-files.md) | read | Retrieves processed output files from iLovePDF. |
| [Download Signed Files](actions/download-signed-files.md) | read | Retrieves signed files from an iLovePDF signature request. |
| [Remove Uploaded File](actions/remove-uploaded-file.md) | delete | Deletes an uploaded file from iLovePDF. |
| [Upload File From URL](actions/upload-file-from-url.md) | create | Uploads a file from a URL to iLovePDF. |
| [Upload Local File](actions/upload-local-file.md) | create | Uploads a local file to iLovePDF. |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signature Request](actions/create-signature-request.md) | create | Creates a signature request in iLovePDF. |
| [Fix Receiver Email](actions/fix-receiver-email.md) | update | Updates a signer email in an iLovePDF signature request. |
| [Fix Signer Phone](actions/fix-signer-phone.md) | update | Updates a signer phone number in an iLovePDF signature request. |
| [Get Receiver Info](actions/get-receiver-info.md) | read | Retrieves signer info from an iLovePDF signature request. |
| [Get Signature Status](actions/get-signature-status.md) | read | Retrieves a signature request from iLovePDF. |
| [Increase Expiration Days](actions/increase-expiration-days.md) | update | Extends signature request expiration in iLovePDF. |
| [List Signatures](actions/list-signatures.md) | read | Retrieves signature requests from iLovePDF. |
| [Send Reminders](actions/send-reminders.md) | update | Sends signature reminders in iLovePDF. |
| [Void Signature](actions/void-signature.md) | update | Voids a signature request in iLovePDF. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Compress PDF](actions/compress-pdf.md) | create | Creates a compressed PDF in iLovePDF. |
| [Connect Task](actions/connect-task.md) | create | Connects an existing task to a follow-up task in iLovePDF. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from iLovePDF. |
| [Edit PDF](actions/edit-pdf.md) | create | Edits a PDF in iLovePDF. |
| [Extract PDF](actions/extract-pdf.md) | create | Extracts pages from a PDF in iLovePDF. |
| [Get Server and Task ID](actions/get-server-and-task-id.md) | create | Creates a task and server assignment in iLovePDF. |
| [Get Signature Server and Task ID](actions/get-signature-server-and-task-id.md) | create | Creates a signature task and server assignment in iLovePDF. |
| [HTML to PDF](actions/html-to-pdf.md) | create | Converts HTML to PDF in iLovePDF. |
| [JPG to PDF](actions/jpg-to-pdf.md) | create | Creates a PDF from JPG files in iLovePDF. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from iLovePDF. |
| [Merge PDF](actions/merge-pdf.md) | create | Creates a merged PDF in iLovePDF. |
| [Office to PDF](actions/office-to-pdf.md) | create | Converts Office files to PDF in iLovePDF. |
| [Page Numbers](actions/page-numbers.md) | create | Adds page numbers to a PDF in iLovePDF. |
| [PDF OCR](actions/pdf-ocr.md) | create | Creates OCR output from a PDF in iLovePDF. |
| [PDF to JPG](actions/pdf-to-jpg.md) | create | Creates JPG files from a PDF in iLovePDF. |
| [PDF to PDF/A](actions/pdf-to-pdfa.md) | create | Converts a PDF to PDF/A in iLovePDF. |
| [Process Files](actions/process-files.md) | create | Processes uploaded files in iLovePDF. |
| [Protect PDF](actions/protect-pdf.md) | create | Protects a PDF in iLovePDF. |
| [Repair PDF](actions/repair-pdf.md) | create | Repairs a PDF in iLovePDF. |
| [Rotate PDF](actions/rotate-pdf.md) | create | Rotates PDF pages in iLovePDF. |
| [Split PDF](actions/split-pdf.md) | create | Creates split PDF files in iLovePDF. |
| [Unlock PDF](actions/unlock-pdf.md) | create | Creates an unlocked PDF in iLovePDF. |
| [Validate PDF/A](actions/validate-pdfa.md) | create | Validates a PDF/A file in iLovePDF. |
| [Watermark PDF](actions/watermark-pdf.md) | create | Adds a watermark to a PDF in iLovePDF. |

