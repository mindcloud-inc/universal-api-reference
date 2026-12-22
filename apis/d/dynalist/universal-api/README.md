# <img src="https://images.mindcloud.co/apps/icons/dynalist_1776085335380.png" alt="Dynalist logo" width="28" height="28"> Dynalist: Universal API

Dynalist is an outlining and note organization service for documents, folders, inbox items, and document nodes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dynalist/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dynalist.io/
- **Vendor API docs:** https://apidocs.dynalist.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents And Folders](actions/list-documents-and-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/list-documents-and-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Read Document](actions/read-document.md) | read | Retrieves a document from Dynalist. |

### Document Node

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Edit Document Nodes](actions/batch-edit-document-nodes.md) | update | Updates multiple document nodes in Dynalist. |
| [Delete Node](actions/delete-node.md) | delete | Deletes a document node from Dynalist. |
| [Insert Node](actions/insert-node.md) | create | Creates a new document node in Dynalist. |
| [Move Node](actions/move-node.md) | update | Moves a document node in Dynalist. |
| [Update Node](actions/update-node.md) | update | Updates a document node in Dynalist. |

### Document Or Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents And Folders](actions/list-documents-and-folders.md) | read | Retrieves documents and folders from Dynalist. |

### Document Version

| Action | Operation | Description |
| --- | --- | --- |
| [Check Documents For Updates](actions/check-documents-for-updates.md) | read | Checks Dynalist documents for updates. |

### File Or Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Edit Files And Folders](actions/batch-edit-files-and-folders.md) | update | Updates multiple files and folders in Dynalist. |
| [Create File](actions/create-file.md) | create | Creates a new file or folder in Dynalist. |
| [Move File](actions/move-file.md) | update | Moves a file or folder in Dynalist. |
| [Rename File](actions/rename-file.md) | update | Renames a file or folder in Dynalist. |

### Inbox Item

| Action | Operation | Description |
| --- | --- | --- |
| [Send Item To Inbox](actions/send-item-to-inbox.md) | create | Creates a new inbox item in Dynalist. |

### Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get Preference](actions/get-preference.md) | read | Retrieves a preference value from Dynalist. |
| [Set Preference](actions/set-preference.md) | update | Updates a preference value in Dynalist. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Dynalist. |

