# <img src="https://images.mindcloud.co/apps/icons/usedesk-png-icon_1775511235318.png" alt="Usedesk logo" width="28" height="28"> Usedesk: Universal API

Manage support tickets, clients, chats, and knowledge base

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/usedesk/latest
- **Category:** Support / Ticketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://usedesk.com
- **Vendor API docs:** https://api.usedocs.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Channels](actions/list-channels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Additional Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Additional Fields](actions/list-additional-fields.md) | read | Retrieves a list of additional ticket fields from Usedesk. |

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Usedesk. |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of agents from Usedesk. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Usedesk. |

### Agent Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Groups](actions/list-agent-groups.md) | read | Retrieves a list of agent groups from Usedesk. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Add Article Rating](actions/add-article-rating.md) | update | Adds a rating to a knowledge base article in Usedesk. |
| [Add Article Views](actions/add-article-views.md) | update | Adds views to a knowledge base article in Usedesk. |
| [Get Article](actions/get-article.md) | read | Retrieves a knowledge base article by ID from Usedesk. |
| [List Articles](actions/list-articles.md) | read | Retrieves a list of knowledge base articles from Usedesk. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves a list of channels from Usedesk. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Change Chat Assignee](actions/change-chat-assignee.md) | update | Updates a chat assignee in Usedesk. |
| [Create Chat](actions/create-chat.md) | create | Creates a new chat in Usedesk. |
| [Send Chat Message](actions/send-chat-message.md) | create | Sends a chat message in Usedesk. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Usedesk. |
| [Get Client](actions/get-client.md) | read | Retrieves a client by ID from Usedesk. |
| [List Clients](actions/list-clients.md) | read | Retrieves a list of clients from Usedesk. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Usedesk. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new ticket comment in Usedesk. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [List Knowledge Base Structure](actions/list-knowledge-base-structure.md) | read | Retrieves knowledge base directories and categories from Usedesk. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves a list of tags from Usedesk. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Usedesk. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket by ID from Usedesk. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves a list of tickets from Usedesk. |
| [Update Ticket](actions/update-ticket.md) | update | Updates an existing ticket in Usedesk. |

