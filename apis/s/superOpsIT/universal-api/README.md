# <img src="https://images.mindcloud.co/apps/icons/super-ops-it_1774303523735.png" alt="SuperOps IT logo" width="28" height="28"> SuperOps IT: Universal API

Manage IT tickets, assets, users, tasks, and sites

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/superOpsIT/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://superops.com
- **Vendor API docs:** https://developer.superops.com/it

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tickets](actions/list-tickets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/list-tickets/run" \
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

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Asset Software](actions/list-asset-software.md) | read |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset](actions/get-asset.md) | read |  |
| [Get Asset Summary](actions/get-asset-summary.md) | read |  |
| [List Assets](actions/list-assets.md) | read |  |
| [Update Asset](actions/update-asset.md) | update |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Conversation](actions/create-ticket-conversation.md) | create |  |
| [List Ticket Conversations](actions/list-ticket-conversations.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create |  |
| [Get Site](actions/get-site.md) | read |  |
| [List Sites](actions/list-sites.md) | read |  |
| [Update Site](actions/update-site.md) | update |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Note](actions/create-ticket-note.md) | create |  |
| [List Ticket Notes](actions/list-ticket-notes.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create |  |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [List Tickets](actions/list-tickets.md) | read |  |
| [Update Ticket](actions/update-ticket.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

