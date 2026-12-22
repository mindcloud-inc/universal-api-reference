# <img src="https://images.mindcloud.co/apps/icons/9l91ie9xth56_1781295192605.png" alt="Comm100 logo" width="28" height="28"> Comm100: Universal API

Comm100 is an AI-powered omnichannel customer service platform for live chat, ticketing, messaging, knowledge base, voice, and customer support operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/comm100/latest
- **Category:** Support / Contact Center
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.comm100.com
- **Vendor API docs:** https://developer.comm100.com/docs/server-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agent Statuses](actions/list-agent-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/comm100/actions/list-agent-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Statuses](actions/list-agent-statuses.md) | read | Retrieves live chat agent statuses from Comm100. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a live chat campaign from Comm100. |
| [Get Campaign Chat Button](actions/get-campaign-chat-button.md) | read | Retrieves campaign chat button settings from Comm100. |
| [Get Campaign Installation](actions/get-campaign-installation.md) | read | Retrieves campaign installation details from Comm100. |
| [Get Campaign Manual Invitation](actions/get-campaign-manual-invitation.md) | read | Retrieves a campaign manual invitation from Comm100. |
| [Get Campaign Pre-Chat](actions/get-campaign-pre-chat.md) | read | Retrieves a campaign pre-chat form from Comm100. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves live chat campaigns from Comm100. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Private Canned Message Category](actions/get-private-canned-message-category.md) | read | Retrieves a private canned message category from Comm100. |
| [Get Public Canned Message Category](actions/get-public-canned-message-category.md) | read | Retrieves a public canned message category from Comm100. |
| [List Private Canned Message Categories](actions/list-private-canned-message-categories.md) | read | Retrieves private canned message categories from Comm100. |
| [List Public Canned Message Categories](actions/list-public-canned-message-categories.md) | read | Retrieves public canned message categories from Comm100. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Profile](actions/get-site-profile.md) | read | Retrieves the site profile from Comm100 settings. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Search Chats](actions/search-chats.md) | read | Searches live chat conversations in Comm100. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Permission](actions/get-permission.md) | read | Retrieves a permission from Comm100 settings. |
| [Get Role Permissions](actions/get-role-permissions.md) | read | Retrieves permissions for a role from Comm100 settings. |
| [List Permissions](actions/list-permissions.md) | read | Retrieves global permissions from Comm100 settings. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Role](actions/get-role.md) | read | Retrieves a role from Comm100 settings. |
| [List Roles](actions/list-roles.md) | read | Retrieves global roles from Comm100 settings. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Global Agent](actions/get-global-agent.md) | read | Retrieves a global agent from Comm100 settings. |
| [List Global Agents](actions/list-global-agents.md) | read | Retrieves global agents from Comm100 settings. |

