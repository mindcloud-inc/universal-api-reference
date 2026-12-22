# <img src="https://images.mindcloud.co/apps/icons/crisp-icon_1776956153661.png" alt="Crisp logo" width="28" height="28"> Crisp: Universal API

Manage Crisp conversations, contacts, websites, and helpdesk content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crisp/latest
- **Category:** Support / Contact Center
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crisp.chat
- **Vendor API docs:** https://docs.crisp.chat/references/rest-api/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Plugin Account](actions/get-plugin-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-plugin-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Connect Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connect Endpoints](actions/get-connect-endpoints.md) | read | Retrieves connect endpoints from Crisp. |

### Connected Website

| Action | Operation | Description |
| --- | --- | --- |
| [List Connected Websites](actions/list-connected-websites.md) | read | Retrieves connected websites from Crisp. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get People Profile](actions/get-people-profile.md) | read | Retrieves a people profile from Crisp. |
| [List People Profiles](actions/list-people-profiles.md) | read | Retrieves people profiles from Crisp. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Crisp. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from Crisp. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create New Conversation](actions/create-new-conversation.md) | create | Creates a new conversation in Crisp. |
| [Get Conversation Metas](actions/get-conversation-metas.md) | read | Retrieves a conversation's metadata from Crisp. |
| [Get Conversation Routing Assign](actions/get-conversation-routing-assign.md) | read | Retrieves a conversation's routing assignment from Crisp. |
| [Get Conversation State](actions/get-conversation-state.md) | read | Retrieves a conversation's state from Crisp. |
| [Get Verify Status For Conversation](actions/get-verify-status-for-conversation.md) | read | Retrieves a conversation's verify status from Crisp. |
| [Remove Conversation](actions/remove-conversation.md) | delete | Deletes an existing conversation from Crisp. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Events](actions/list-conversation-events.md) | read | Retrieves events for a Crisp conversation. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Files](actions/list-conversation-files.md) | read | Retrieves files for a Crisp conversation. |

### Helpdesk

| Action | Operation | Description |
| --- | --- | --- |
| [Resolve Helpdesk](actions/resolve-helpdesk.md) | read | Retrieves helpdesk information for a website in Crisp. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Messages In Conversation](actions/get-messages-in-conversation.md) | read | Retrieves messages in a Crisp conversation. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message In Conversation](actions/send-message-in-conversation.md) | create | Sends a message in a Crisp conversation. |

### People Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get People Data](actions/get-people-data.md) | read | Retrieves people data from Crisp. |

### People Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get People Statistics](actions/get-people-statistics.md) | read | Retrieves people statistics from Crisp. |

### Plugin Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plugin Account](actions/get-plugin-account.md) | read | Retrieves your plugin account from Crisp. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Operator](actions/get-website-operator.md) | read | Retrieves a website operator from Crisp. |
| [List Website Operators](actions/list-website-operators.md) | read | Retrieves website operators from Crisp. |

### Visitor

| Action | Operation | Description |
| --- | --- | --- |
| [List Visitors](actions/list-visitors.md) | read | Retrieves visitors from Crisp. |

### Visitor Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Visitors](actions/count-visitors.md) | read | Retrieves a visitor count from Crisp. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website](actions/get-website.md) | read | Retrieves a website from Crisp. |

### Website Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Availability Status](actions/get-website-availability-status.md) | read | Retrieves website availability status from Crisp. |

