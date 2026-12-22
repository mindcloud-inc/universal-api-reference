# <img src="https://images.mindcloud.co/apps/icons/koncile-icon-256_1776956976194.png" alt="Koncile OCR logo" width="28" height="28"> Koncile OCR: Universal API

Koncile OCR is an AI-powered document extraction platform for managing folders, templates, fields, instructions, uploads, tasks, and extracted document data through the Koncile REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/koncileOCR/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.koncile.ai/en
- **Vendor API docs:** https://docs.koncile.ai/api-setup/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Key](actions/check-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/check-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Key](actions/check-api-key.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Get Document Data](actions/get-document-data.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create |  |
| [Delete Field](actions/delete-field.md) | delete |  |
| [Get Field](actions/get-field.md) | read |  |
| [Update Field](actions/update-field.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read |  |
| [Download Files Batch](actions/download-files-batch.md) | read |  |
| [Upload File](actions/upload-file.md) | create |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Instruction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Instruction](actions/create-instruction.md) | create |  |
| [Delete Instruction](actions/delete-instruction.md) | delete |  |
| [Get Instruction](actions/get-instruction.md) | read |  |
| [Update Instruction](actions/update-instruction.md) | update |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Task Result](actions/retrieve-task-result.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [Delete Template](actions/delete-template.md) | delete |  |
| [Get Template](actions/get-template.md) | read |  |
| [Update Template](actions/update-template.md) | update |  |

