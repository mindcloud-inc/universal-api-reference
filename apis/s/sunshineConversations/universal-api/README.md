# <img src="https://images.mindcloud.co/apps/icons/favicon-developer-zendesk-com-48x48_1777046701048.png" alt="Sunshine Conversations logo" width="28" height="28"> Sunshine Conversations: Universal API

Sunshine Conversations is Zendesk's messaging platform API for managing conversations, users, integrations, messages, switchboards, webhooks, and related messaging resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sunshineConversations/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zendesk.com/service/messaging/
- **Vendor API docs:** https://developer.zendesk.com/documentation/conversations/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Integrations](actions/list-integrations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sunshineConversations/actions/list-integrations/run" \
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

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Post Activity](actions/post-activity.md) | create | Posts conversation activity events to Sunshine Conversations. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Key](actions/get-app-key.md) | read | Retrieves an app API key from Sunshine Conversations. |
| [List App Keys](actions/list-app-keys.md) | read | Retrieves app API keys from Sunshine Conversations. |
| [List Integration Keys](actions/list-integration-keys.md) | read | Retrieves integration API keys from Sunshine Conversations. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get App](actions/get-app.md) | read | Retrieves app details from Sunshine Conversations. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in Sunshine Conversations. |
| [Delete Conversation](actions/delete-conversation.md) | delete | Deletes a conversation, its messages, and attachments from Sunshine Conversations. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Sunshine Conversations. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves app conversations from Sunshine Conversations. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in Sunshine Conversations. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Retrieves a user's devices from Sunshine Conversations. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration](actions/get-integration.md) | read | Retrieves an integration from Sunshine Conversations. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves configured integrations from Sunshine Conversations. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from a Sunshine Conversations conversation. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from a Sunshine Conversations conversation. |
| [Post Message](actions/post-message.md) | create | Creates a new message in a Sunshine Conversations conversation. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves a user's clients from Sunshine Conversations. |
| [List Switchboards](actions/list-switchboards.md) | read | Retrieves app switchboards from Sunshine Conversations. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Sunshine Conversations. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user, clients, and conversation history from Sunshine Conversations. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Sunshine Conversations. |
| [List Participants](actions/list-participants.md) | read | Retrieves conversation participants from Sunshine Conversations. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Sunshine Conversations. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves integration webhooks from Sunshine Conversations. |

