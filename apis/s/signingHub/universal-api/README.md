# <img src="https://images.mindcloud.co/apps/icons/signing-hub_1774978819678.png" alt="SigningHub logo" width="28" height="28"> SigningHub: Universal API

Send, review, approve, and sign documents digitally

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/signingHub/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.signinghub.com/
- **Vendor API docs:** https://manuals.nsignhub.com/latest/Api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from SigningHub. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [List Attachments](actions/list-attachments.md) | read | Retrieves attachments from SigningHub. |
| [Upload Attachment](actions/upload-attachment.md) | create | Uploads an attachment to SigningHub. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attachment](actions/delete-attachment.md) | delete | Deletes an attachment from SigningHub. |
| [Download Attachment](actions/download-attachment.md) | read | Downloads an attachment from SigningHub. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Add Digital Signature Field](actions/add-digital-signature-field.md) | create | Adds a digital signature field in SigningHub. |
| [Add Text Box Field](actions/add-text-box-field.md) | create | Adds a text box field in SigningHub. |
| [Get Document Details](actions/get-document-details.md) | read | Retrieves document details from SigningHub. |
| [Get Document Verification](actions/get-document-verification.md) | read | Retrieves document verification details from SigningHub. |
| [Upload Document](actions/upload-document.md) | create | Uploads a document to SigningHub. |
| [Upload Document Base64](actions/upload-document-base64.md) | create | Uploads a base64 document to SigningHub. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Change Document Order](actions/change-document-order.md) | update | Updates document order in SigningHub. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from SigningHub. |
| [Download Document](actions/download-document.md) | read | Downloads a document from SigningHub. |
| [Download Package](actions/download-package.md) | read | Downloads a package from SigningHub. |
| [Fill Form Fields](actions/fill-form-fields.md) | update | Fills form fields in SigningHub. |
| [Merge All Documents](actions/merge-all-documents.md) | create | Merges all documents in a package in SigningHub. |
| [Rename Document](actions/rename-document.md) | update | Renames a document in SigningHub. |
| [Sign Document](actions/sign-document.md) | create | Signs a document in SigningHub. |
| [Update Document](actions/update-document.md) | update | Updates a document in SigningHub. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Fields](actions/list-document-fields.md) | read | Retrieves document fields from SigningHub. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Sign Packages](actions/bulk-sign-packages.md) | create | Signs packages in bulk in SigningHub. |
| [Delete Package](actions/delete-package.md) | delete | Deletes a package from SigningHub. |
| [Move Package To Folder](actions/move-package-to-folder.md) | update | Moves a package to a folder in SigningHub. |
| [Rename Package](actions/rename-package.md) | update | Renames a package in SigningHub. |
| [Validate Bulk Sign Packages](actions/validate-bulk-sign-packages.md) | create | Validates packages for bulk signing in SigningHub. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Add Package](actions/add-package.md) | create | Creates a package in SigningHub. |
| [Get Package Details](actions/get-package-details.md) | read | Retrieves package details from SigningHub. |
| [Get Package Timeline](actions/get-package-timeline.md) | read | Retrieves package timeline details from SigningHub. |
| [Get Package Verification](actions/get-package-verification.md) | read | Retrieves package verification details from SigningHub. |
| [List Packages](actions/list-packages.md) | read | Retrieves packages from SigningHub. |

### Signature Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signature Settings](actions/get-signature-settings.md) | read | Retrieves signature settings from SigningHub. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Send Reminder](actions/send-reminder.md) | create | Sends a workflow reminder in SigningHub. |
| [Share Document Package](actions/share-document-package.md) | create | Shares a document package in SigningHub. |
| [Start New Workflow From Existing Package](actions/start-new-workflow-from-existing-package.md) | create | Creates a new workflow from an existing package in SigningHub. |

### Workflow User

| Action | Operation | Description |
| --- | --- | --- |
| [Add Workflow Users](actions/add-workflow-users.md) | create | Adds users to a workflow in SigningHub. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Details](actions/get-workflow-details.md) | read | Retrieves workflow details from SigningHub. |
| [List Workflow Users](actions/list-workflow-users.md) | read | Retrieves workflow users from SigningHub. |
| [Recall Document](actions/recall-document.md) | delete | Recalls a document workflow in SigningHub. |
| [Update Workflow User Permissions](actions/update-workflow-user-permissions.md) | update | Updates workflow user permissions in SigningHub. |

