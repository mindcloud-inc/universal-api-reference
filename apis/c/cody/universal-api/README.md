# <img src="https://images.mindcloud.co/apps/icons/group-1_1781294654070.png" alt="Cody logo" width="28" height="28"> Cody: Universal API

Cody is an AI-powered knowledge base for employees that lets you manage bots, conversations, documents, folders, messages, and uploads through the Cody API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cody/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getcody.ai/
- **Vendor API docs:** https://developers.meetcody.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Conversation](actions/get-conversation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cody/actions/get-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (21)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Delete Conversation](actions/delete-conversation.md) | delete |  |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |
| [Update Conversation](actions/update-conversation.md) | update |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |
| [Create Document from File](actions/create-document-from-file.md) | create |  |
| [Create Document from Webpage](actions/create-document-from-webpage.md) | create |  |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |
| [Send Message](actions/send-message.md) | create |  |

### Message Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message for Stream](actions/send-message-for-stream.md) | create |  |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Upload URL](actions/get-upload-url.md) | create |  |

