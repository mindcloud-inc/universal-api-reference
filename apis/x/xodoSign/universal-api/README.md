# <img src="https://images.mindcloud.co/apps/icons/xodo-pdf-reader_1774905248079.jpeg" alt="Xodo Sign logo" width="28" height="28"> Xodo Sign: Universal API

Xodo Sign is an e-signature platform for sending documents for legally binding signatures, managing templates, and tracking audit trails.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xodoSign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://xodo.com/fr
- **Vendor API docs:** https://eversign.com/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Businesses](actions/list-businesses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/list-businesses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Bulk Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Job](actions/create-bulk-job.md) | create | Creates a new bulk job in Xodo Sign. |
| [Get Bulk Job](actions/get-bulk-job.md) | read | Retrieves a bulk job from Xodo Sign. |
| [Get Bulk Job Status](actions/get-bulk-job-status.md) | read | Retrieves bulk job status from Xodo Sign. |
| [List Bulk Job Documents](actions/list-bulk-job-documents.md) | read | Retrieves documents from a bulk job in Xodo Sign. |

### Bulk Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [List Bulk Jobs](actions/list-bulk-jobs.md) | read | Retrieves bulk jobs from Xodo Sign. |

### Bulk Sending

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Bulk Sending CSV](actions/validate-bulk-sending-csv.md) | read | Validates a bulk sending CSV for a template in Xodo Sign. |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [List Businesses](actions/list-businesses.md) | read | Retrieves businesses from Xodo Sign. |

### Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Blank Bulk CSV](actions/generate-blank-bulk-csv.md) | read | Retrieves a blank bulk sending CSV for a template in Xodo Sign. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Document](actions/cancel-document.md) | delete | Cancels an existing document in Xodo Sign. |
| [Create Document](actions/create-document.md) | create | Creates a new document in Xodo Sign. |
| [Delete Document or Template](actions/delete-document-or-template.md) | delete | Deletes an existing document or template from Xodo Sign. |
| [Get Document or Template](actions/get-document-or-template.md) | read | Retrieves a document or template from Xodo Sign. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Xodo Sign. |
| [Reassign Signer](actions/reassign-signer.md) | update | Reassigns a document signer to another person in Xodo Sign. |
| [Send Reminder](actions/send-reminder.md) | update | Sends a reminder to a document signer in Xodo Sign. |
| [Trash Document or Template](actions/trash-document-or-template.md) | delete | Moves a document or template to trash in Xodo Sign. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Xodo Sign. |

### Log

| Action | Operation | Description |
| --- | --- | --- |
| [Audit Log](actions/audit-log.md) | read | Retrieves a document audit log from Xodo Sign. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Download Final PDF](actions/download-final-pdf.md) | read | Retrieves the final PDF from Xodo Sign. |
| [Download Original PDF](actions/download-original-pdf.md) | read | Retrieves the original PDF from Xodo Sign. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Xodo Sign. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Xodo Sign. |
| [Use Template](actions/use-template.md) | create | Creates a new document from a template in Xodo Sign. |

