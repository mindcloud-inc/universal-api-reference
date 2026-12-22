# <img src="https://images.mindcloud.co/apps/icons/papersign_1774455599114.png" alt="Papersign logo" width="28" height="28"> Papersign: Universal API

Send, sign, and manage documents with Papersign

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/papersign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://papersign.com/
- **Vendor API docs:** https://paperform.readme.io/reference/getting-started-1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Papersign Spaces](actions/list-papersign-spaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Papersign Document

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Papersign Document](actions/cancel-papersign-document.md) | update |  |
| [Copy Papersign Document](actions/copy-papersign-document.md) | create |  |
| [Get Papersign Document](actions/get-papersign-document.md) | read |  |
| [List Papersign Documents](actions/list-papersign-documents.md) | read |  |
| [Move Papersign Document](actions/move-papersign-document.md) | update |  |
| [Send Papersign Document](actions/send-papersign-document.md) | update |  |

### Papersign Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Papersign Folder](actions/create-papersign-folder.md) | create |  |
| [List Papersign Folders](actions/list-papersign-folders.md) | read |  |

### Papersign Folder Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Papersign Folder Webhook](actions/create-papersign-folder-webhook.md) | create |  |
| [Delete Papersign Folder Webhook](actions/delete-papersign-folder-webhook.md) | delete |  |
| [List Papersign Folder Webhooks](actions/list-papersign-folder-webhooks.md) | read |  |
| [Update Papersign Folder Webhook](actions/update-papersign-folder-webhook.md) | update |  |

### Papersign Space

| Action | Operation | Description |
| --- | --- | --- |
| [List Papersign Spaces](actions/list-papersign-spaces.md) | read |  |

