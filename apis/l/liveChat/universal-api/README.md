# <img src="https://images.mindcloud.co/apps/icons/live-chat_1773324719076.png" alt="LiveChat logo" width="28" height="28"> LiveChat: Universal API

Manage LiveChat chats, customers, routing, and messaging operations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/liveChat/latest
- **Category:** Support / Ticketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.livechat.com/
- **Vendor API docs:** https://platform.text.com/docs/messaging/agent-chat-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Chats](actions/list-chats.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveChat/actions/list-chats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Agents For Transfer](actions/list-agents-for-transfer.md) | read | Retrieves agents available for chat transfer in LiveChat. |

### Archive

| Action | Operation | Description |
| --- | --- | --- |
| [List Archives](actions/list-archives.md) | read | Retrieves archived chats and thread events from LiveChat. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Deactivate Chat](actions/deactivate-chat.md) | update | Updates a chat by deactivating it in LiveChat. |
| [Follow Chat](actions/follow-chat.md) | update | Updates a chat by following it in LiveChat. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat with thread details from LiveChat. |
| [List Chats](actions/list-chats.md) | read | Retrieves accessible chat summaries from LiveChat. |
| [Resume Chat](actions/resume-chat.md) | create | Restarts an archived chat in LiveChat. |
| [Start Chat](actions/start-chat.md) | create | Creates a new chat in LiveChat. |
| [Transfer Chat](actions/transfer-chat.md) | update | Updates a chat by transferring it in LiveChat. |
| [Unfollow Chat](actions/unfollow-chat.md) | update | Updates a chat by unfollowing it in LiveChat. |
| [Update Chat Properties](actions/update-chat-properties.md) | update | Updates existing chat properties in LiveChat. |

### Chat User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Chat](actions/add-user-to-chat.md) | update | Updates a chat by adding a user in LiveChat. |
| [Remove User From Chat](actions/remove-user-from-chat.md) | update | Updates a chat by removing a user in LiveChat. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves detailed customer information from LiveChat. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in LiveChat. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Events As Seen](actions/mark-events-as-seen.md) | update | Updates chat events as seen in LiveChat. |
| [Send Event](actions/send-event.md) | create | Sends a new event in LiveChat. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Creates a temporary file upload in LiveChat. |

### Rich Message Postback

| Action | Operation | Description |
| --- | --- | --- |
| [Send Rich Message Postback](actions/send-rich-message-postback.md) | create | Sends a rich message postback in LiveChat. |

### Routing Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Routing Statuses](actions/list-routing-statuses.md) | read | Retrieves agent routing statuses from LiveChat. |
| [Set Routing Status](actions/set-routing-status.md) | update | Updates an agent routing status in LiveChat. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [List Threads](actions/list-threads.md) | read | Retrieves accessible chat threads from LiveChat. |
| [Tag Thread](actions/tag-thread.md) | update | Updates a thread by tagging it in LiveChat. |
| [Untag Thread](actions/untag-thread.md) | update | Updates a thread by untagging it in LiveChat. |

