# <img src="https://images.mindcloud.co/apps/icons/apple-icon_1776273178341.png" alt="GrooveHQ logo" width="28" height="28"> GrooveHQ: Universal API

GrooveHQ customer support and help desk platform for tickets, messages, customers, agents, groups, and knowledge base content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/grooveHQ/latest
- **Category:** Support / Ticketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.groovehq.com/
- **Vendor API docs:** https://doc.groovehq.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Search Knowledge Base Categories](actions/search-kb-categories.md) | read | Searches knowledge base categories in GrooveHQ. |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [List Mailboxes](actions/list-mailboxes.md) | read | Retrieves mailboxes from GrooveHQ. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Knowledge Base](actions/get-knowledge-base.md) | read | Retrieves a knowledge base from GrooveHQ. |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read | Retrieves knowledge bases from GrooveHQ. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from GrooveHQ by email. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from GrooveHQ. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in GrooveHQ. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from GrooveHQ. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from GrooveHQ. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Search Knowledge Base Articles](actions/search-kb-articles.md) | read | Searches public knowledge base articles in GrooveHQ. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message in a GrooveHQ ticket. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from GrooveHQ. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages for a ticket in GrooveHQ. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget](actions/get-widget.md) | read | Retrieves a public widget from GrooveHQ. |
| [List Widgets](actions/list-widgets.md) | read | Retrieves widgets from GrooveHQ. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Counts](actions/list-ticket-counts.md) | read | Retrieves ticket counts by folder from GrooveHQ. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Add Ticket Labels](actions/add-ticket-labels.md) | update | Adds labels to a ticket in GrooveHQ. |
| [Change Ticket Mailbox](actions/change-ticket-mailbox.md) | update | Changes a ticket's mailbox in GrooveHQ. |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in GrooveHQ. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from GrooveHQ. |
| [Get Ticket State](actions/get-ticket-state.md) | read | Retrieves a ticket's state from GrooveHQ. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from GrooveHQ. |
| [Replace Ticket Labels](actions/replace-ticket-labels.md) | update | Replaces all labels on a ticket in GrooveHQ. |
| [Update Ticket Assignee](actions/update-ticket-assignee.md) | update | Updates a ticket's assignee in GrooveHQ. |
| [Update Ticket Group](actions/update-ticket-group.md) | update | Updates a ticket's assigned group in GrooveHQ. |
| [Update Ticket State](actions/update-ticket-state.md) | update | Updates a ticket's state in GrooveHQ. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from GrooveHQ by email. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from GrooveHQ. |
| [Get Ticket Assignee](actions/get-ticket-assignee.md) | read | Retrieves a ticket's assignee from GrooveHQ. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from GrooveHQ. |

