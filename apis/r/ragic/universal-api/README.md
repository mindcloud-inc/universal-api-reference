# <img src="https://images.mindcloud.co/apps/icons/ragic_1773777790065.png" alt="Ragic logo" width="28" height="28"> Ragic: Universal API

Build databases, manage forms, and automate business workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ragic/latest
- **Category:** IT Operations / Database
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ragic.com/
- **Vendor API docs:** https://www.ragic.com/docs/api/en/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Records](actions/list-records.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ragic/actions/list-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tabFolderPath": "ragic-setup",
    "sheetIndex": "1"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Action Button

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Action Button](actions/execute-action-button.md) | update | Executes an action button on a Ragic record. |
| [List Action Buttons](actions/list-action-buttons.md) | read | Retrieves action buttons from Ragic. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Record Comment](actions/add-record-comment.md) | update | Adds a comment to a record in Ragic. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment / File](actions/get-attachment-file.md) | read | Retrieves an attachment or file from Ragic. |

### Mass Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mass Task Status](actions/get-mass-task-status.md) | read | Retrieves mass task status from Ragic. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in Ragic. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from Ragic. |
| [Get Custom Print Report](actions/get-custom-print-report.md) | read | Retrieves a custom print report from Ragic. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from Ragic. |
| [Get Record As Excel](actions/get-record-as-excel.md) | read | Retrieves a record as Excel from Ragic. |
| [Get Record As HTML](actions/get-record-as-html.md) | read | Retrieves a record as HTML from Ragic. |
| [Get Record As PDF](actions/get-record-as-pdf.md) | read | Retrieves a record as PDF from Ragic. |
| [Import From URL](actions/import-from-url.md) | create | Imports records into Ragic from a URL. |
| [List Records](actions/list-records.md) | read | Retrieves records from Ragic. |
| [Lock Record](actions/lock-record.md) | update | Locks a record in Ragic. |
| [Mass Approve Records](actions/mass-approve-records.md) | update | Approves multiple records in Ragic. |
| [Mass Execute Action Button](actions/mass-execute-action-button.md) | update | Executes an action button on multiple Ragic records. |
| [Mass Lock Records](actions/mass-lock-records.md) | update | Locks multiple records in Ragic. |
| [Mass Reject Records](actions/mass-reject-records.md) | update | Rejects multiple records in Ragic. |
| [Mass Search And Replace](actions/mass-search-and-replace.md) | update | Replaces matching values across multiple Ragic records. |
| [Mass Unlock Records](actions/mass-unlock-records.md) | update | Unlocks multiple records in Ragic. |
| [Mass Update Records](actions/mass-update-records.md) | update | Updates multiple records in Ragic. |
| [Patch Record](actions/patch-record.md) | update | Partially updates an existing record in Ragic. |
| [Replace Record](actions/replace-record.md) | update | Replaces an existing record in Ragic. |
| [Unlock Record](actions/unlock-record.md) | update | Unlocks a record in Ragic. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in Ragic. |
| [Upload Files and Images](actions/upload-files-and-images.md) | create | Uploads files and images to Ragic. |

### Webhook Public Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Public Key As PEM](actions/get-webhook-public-key-as-pem.md) | read | Retrieves the Ragic webhook public key as PEM. |
| [Get Webhook Public Key As String](actions/get-webhook-public-key-as-string.md) | read | Retrieves the Ragic webhook public key as a string. |

