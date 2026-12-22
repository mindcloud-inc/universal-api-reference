# <img src="https://images.mindcloud.co/apps/icons/eversign_1776279218288.png" alt="Eversign logo" width="28" height="28"> Eversign: Universal API

Use Eversign (Xodo Sign) to manage businesses, documents, templates, bulk jobs, files, and audit logs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eversign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eversign.com
- **Vendor API docs:** https://eversign.com/api/documentation/methods

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Businesses](actions/list-businesses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eversign/actions/list-businesses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [Audit Log](actions/audit-log.md) | read | Retrieves a document audit log from Eversign. |

### Bulk Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Bulk Jobs](actions/list-bulk-jobs.md) | read | Retrieves bulk sending jobs from Eversign. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Document](actions/cancel-document.md) | update | Cancels an existing document in Eversign. |
| [Create Draft Document](actions/create-draft-document.md) | create | Creates a draft document in Eversign. |
| [Create Embedded Document](actions/create-embedded-document.md) | create | Creates an embedded signing document in Eversign. |
| [Create My Action Document](actions/create-my-action-document.md) | create | Creates a document assigned to you in Eversign. |
| [Create Sandbox Document](actions/create-sandbox-document.md) | create | Creates a sandbox document in Eversign. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Eversign. |
| [Download Document PDF](actions/download-document-pdf.md) | read | Downloads a document PDF from Eversign. |
| [Download Final PDF](actions/download-final-pdf.md) | read | Downloads a final document PDF from Eversign. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Eversign by hash. |
| [List Cancelled Documents](actions/list-cancelled-documents.md) | read | Retrieves cancelled documents from your Eversign account. |
| [List Documents](actions/list-documents.md) | read | Retrieves document records from your Eversign account. |
| [List Draft Documents](actions/list-draft-documents.md) | read | Retrieves draft documents from your Eversign account. |
| [List My Action Required Documents](actions/list-my-action-required-documents.md) | read | Retrieves documents requiring your action in Eversign. |
| [List Waiting For Others Documents](actions/list-waiting-for-others-documents.md) | read | Retrieves documents waiting for other signers in Eversign. |
| [Reassign Signer](actions/reassign-signer.md) | update | Reassigns a signer on a document in Eversign. |
| [Send Reminder](actions/send-reminder.md) | update | Sends a signer reminder in Eversign. |
| [Trash Document](actions/trash-document.md) | delete | Moves a document to trash in Eversign. |
| [Use Template](actions/use-template.md) | create | Creates a document from a template in Eversign. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates an active template in Eversign. |
| [Create Template Draft](actions/create-template-draft.md) | create | Creates a draft template in Eversign. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Eversign. |
| [Download Template PDF](actions/download-template-pdf.md) | read | Downloads a template PDF from Eversign. |
| [Generate Blank CSV](actions/generate-blank-csv.md) | read | Downloads a blank bulk-send CSV from Eversign. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Eversign by hash. |
| [List Template Drafts](actions/list-template-drafts.md) | read | Retrieves draft templates from your Eversign account. |
| [List Templates](actions/list-templates.md) | read | Retrieves active templates from your Eversign account. |
| [Trash Template](actions/trash-template.md) | delete | Moves a template to trash in Eversign. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Businesses](actions/list-businesses.md) | read | Retrieves business records from your Eversign account. |

