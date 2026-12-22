# <img src="https://images.mindcloud.co/apps/icons/dashly_1774635033262.png" alt="Dashly logo" width="28" height="28"> Dashly: Universal API

Manage live chat, leads, and customer conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dashly/latest
- **Category:** Marketing
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dashly.io/
- **Vendor API docs:** https://developers.dashly.io/webapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Channels](actions/list-channels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashly/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (21)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from a Dashly app. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation Parts](actions/get-conversation-parts.md) | read | Retrieves parts from a Dashly conversation. |
| [Reply In Conversation](actions/reply-in-conversation.md) | create | Creates a reply in a Dashly conversation. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation Tag](actions/add-conversation-tag.md) | update | Adds a tag to a Dashly conversation. |
| [Assign Conversation](actions/assign-conversation.md) | update | Updates a conversation assignment in Dashly. |
| [Close Conversation](actions/close-conversation.md) | update | Updates a Dashly conversation to closed status. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a Dashly conversation by ID. |
| [List App Conversations](actions/list-app-conversations.md) | read | Retrieves conversations from a Dashly app. |
| [List User Conversations](actions/list-user-conversations.md) | read | Retrieves conversations for a Dashly user. |
| [Remove Conversation Tag](actions/remove-conversation-tag.md) | delete | Deletes a tag from a Dashly conversation. |
| [Send Manual Message To User](actions/send-manual-message-to-user.md) | create | Sends a manual message to a Dashly user. |
| [Set Conversation Typing Indicator](actions/set-conversation-typing-indicator.md) | update | Sets the typing indicator in a Dashly conversation. |
| [Start Conversation For User](actions/start-conversation-for-user.md) | create | Starts a conversation on behalf of a Dashly user. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List User Events](actions/list-user-events.md) | read | Retrieves events for a Dashly user. |
| [Track User Event](actions/track-user-event.md) | create | Tracks an event for a Dashly user. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a Dashly user by identifier. |
| [Import User Properties from CSV](actions/import-user-properties-from-csv.md) | create | Imports user properties into Dashly from CSV. |
| [List Active Users](actions/list-active-users.md) | read | Retrieves active users from a Dashly app. |
| [List Users](actions/list-users.md) | read | Retrieves users from a Dashly app. |
| [Set User Presence](actions/set-user-presence.md) | update | Sends a heartbeat signal for a Dashly user. |
| [Set User Properties](actions/set-user-properties.md) | update | Updates properties for a Dashly user. |

