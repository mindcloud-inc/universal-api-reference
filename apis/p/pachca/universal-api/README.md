# <img src="https://images.mindcloud.co/apps/icons/favicon-dev-pachca-com-48x48-1_1777386576752.png" alt="Pachca logo" width="28" height="28"> Pachca: Universal API

Pachca is a corporate messenger API for workspace communication, employee management, chats, messages, tasks, bots, webhooks, and security events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pachca/latest
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pachca.com/
- **Vendor API docs:** https://dev.pachca.com/guides/authorization

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get token info](actions/get-token-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachca/actions/get-token-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create chat](actions/create-chat.md) | create |  |
| [Get chat](actions/get-chat.md) | read |  |
| [List chats](actions/list-chats.md) | read |  |
| [Search chats](actions/search-chats.md) | read |  |

### Chat Member

| Action | Operation | Description |
| --- | --- | --- |
| [List chat members](actions/list-chat-members.md) | read |  |

### Custom Property

| Action | Operation | Description |
| --- | --- | --- |
| [List custom properties](actions/list-custom-properties.md) | read |  |

### Group Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get group tag](actions/get-group-tag.md) | read |  |
| [List group tags](actions/list-group-tags.md) | read |  |

### Group Tag User

| Action | Operation | Description |
| --- | --- | --- |
| [List group tag users](actions/list-group-tag-users.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create message](actions/create-message.md) | create |  |
| [Delete message](actions/delete-message.md) | delete |  |
| [Get message](actions/get-message.md) | read |  |
| [List messages](actions/list-messages.md) | read |  |
| [Search messages](actions/search-messages.md) | read |  |
| [Update message](actions/update-message.md) | update |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get profile](actions/get-profile.md) | read |  |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [List message reactions](actions/list-message-reactions.md) | read |  |

### Read Member Id

| Action | Operation | Description |
| --- | --- | --- |
| [List message read member IDs](actions/list-message-read-member-ids.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get profile status](actions/get-profile-status.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create task](actions/create-task.md) | create |  |
| [Delete task](actions/delete-task.md) | delete |  |
| [Get task](actions/get-task.md) | read |  |
| [List tasks](actions/list-tasks.md) | read |  |
| [Update task](actions/update-task.md) | update |  |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Get thread](actions/get-thread.md) | read |  |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get token info](actions/get-token-info.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get user](actions/get-user.md) | read |  |
| [List users](actions/list-users.md) | read |  |
| [Search users](actions/search-users.md) | read |  |

