# <img src="https://images.mindcloud.co/apps/icons/zoho-writer-logo_1775233594834.png" alt="Zoho Writer logo" width="28" height="28"> Zoho Writer: Universal API

Create, merge, combine, sign, and manage Writer documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoWriter/latest
- **Category:** Content & Files / Storage
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/writer/
- **Vendor API docs:** https://www.zoho.com/writer/help/api/v1/getting-started.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents](actions/list-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWriter/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Document](actions/copy-document.md) | create | Creates a copy of a document in Zoho Writer. |
| [Create/Upload Documents](actions/create-upload-documents.md) | create | Creates or uploads a document in Zoho Writer. |
| [Delete Document Permanently](actions/delete-document-permanently.md) | delete | Deletes a document permanently from Zoho Writer. |
| [Download Document](actions/download-document.md) | read | Downloads a document from Zoho Writer. |
| [Get All Fields](actions/get-all-fields.md) | read | Retrieves all fields from a Zoho Writer document. |
| [Get Document Details](actions/get-document-details.md) | read | Retrieves document details from Zoho Writer. |
| [Get Document Metrics](actions/get-document-metrics.md) | read | Retrieves document metrics from Zoho Writer. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Zoho Writer. |
| [Rename Document](actions/rename-document.md) | update | Renames a document in Zoho Writer. |
| [Restore Document](actions/restore-document.md) | update | Restores a document in Zoho Writer. |
| [Trash Document](actions/trash-document.md) | delete | Moves a document to trash in Zoho Writer. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Combine And Deliver Via Webhook](actions/combine-and-deliver-via-webhook.md) | create | Combines documents and delivers them via webhook in Zoho Writer. |
| [Combine And Store](actions/combine-and-store.md) | create | Combines documents and stores them in Zoho Writer. |
| [Enable Or Disable Track Changes](actions/enable-or-disable-track-changes.md) | update | Enables or disables track changes in Zoho Writer. |
| [Lock Or Unlock Document](actions/lock-or-unlock-document.md) | update | Locks or unlocks a document in Zoho Writer. |
| [Merge And Email](actions/merge-and-email.md) | create | Merges a document and emails it in Zoho Writer. |
| [Merge and Store V2](actions/merge-and-store-v2.md) | create | Merges a document and stores it in Zoho Writer. |
| [Merge Document](actions/merge-document.md) | create | Merges a document in Zoho Writer. |
| [Publish Document](actions/publish-document.md) | update | Publishes a document in Zoho Writer. |
| [Search Documents](actions/search-documents.md) | read | Finds documents in Zoho Writer. |
| [Unpublish Document](actions/unpublish-document.md) | update | Unpublishes a document in Zoho Writer. |
| [Update Document Description](actions/update-document-description.md) | update | Updates a document description in Zoho Writer. |

### Fillable Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Fillable Templates](actions/list-fillable-templates.md) | read | Retrieves fillable templates from Zoho Writer. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Zoho Writer. |

### Merge Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Merge Templates](actions/list-merge-templates.md) | read | Retrieves merge templates from Zoho Writer. |

### Sign Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Sign Templates](actions/list-sign-templates.md) | read | Retrieves sign templates from Zoho Writer. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a template in Zoho Writer. |
| [Get Template Details](actions/get-template-details.md) | read | Retrieves template details from Zoho Writer. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Zoho Writer. |

