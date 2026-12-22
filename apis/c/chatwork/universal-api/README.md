# <img src="https://images.mindcloud.co/apps/icons/1a5a0497-c431-45f9-953d-41c3f58215ee_1775152776702.png" alt="Chatwork logo" width="28" height="28"> Chatwork: Universal API

Chat, manage tasks, and share files in Chatwork

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatwork/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://go.chatwork.com/en
- **Vendor API docs:** https://developer.chatwork.com/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group Chat](actions/create-group-chat.md) | create |  |
| [Get Chat](actions/get-chat.md) | read |  |
| [Leave or Delete Chat](actions/leave-or-delete-chat.md) | delete |  |
| [List Chats](actions/list-chats.md) | read |  |
| [Update Chat](actions/update-chat.md) | update |  |

### Chat Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Chat Members](actions/list-chat-members.md) | read |  |
| [Update Chat Members](actions/update-chat-members.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat File](actions/get-chat-file.md) | read |  |
| [List Chat Files](actions/list-chat-files.md) | read |  |
| [Upload Chat File](actions/upload-chat-file.md) | create |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Chat Message](actions/delete-chat-message.md) | delete |  |
| [Get Chat Message](actions/get-chat-message.md) | read |  |
| [List Chat Messages](actions/list-chat-messages.md) | read |  |
| [Post Chat Message](actions/post-chat-message.md) | create |  |
| [Update Chat Message](actions/update-chat-message.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Message Unread](actions/mark-message-unread.md) | update |  |
| [Mark Messages Read](actions/mark-messages-read.md) | update |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Status](actions/get-my-status.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Task](actions/create-chat-task.md) | create |  |
| [Get Chat Task](actions/get-chat-task.md) | read |  |
| [List Chat Tasks](actions/list-chat-tasks.md) | read |  |
| [List My Tasks](actions/list-my-tasks.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Update Chat Task Completion Status](actions/update-chat-task-completion-status.md) | update |  |

