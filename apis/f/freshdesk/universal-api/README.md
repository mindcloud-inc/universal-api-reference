# <img src="https://images.mindcloud.co/apps/icons/freshdesk_1773085268030.png" alt="Freshdesk logo" width="28" height="28"> Freshdesk: Universal API

Freshdesk: Manage tickets, contacts, and support conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freshdesk/latest
- **Category:** Support / Ticketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.freshworks.com/freshdesk/
- **Vendor API docs:** https://developers.freshdesk.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Currently Authenticated Agent](actions/get-currently-authenticated-agent.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshdesk/actions/get-currently-authenticated-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from Freshdesk by ID. |
| [Get Currently Authenticated Agent](actions/get-currently-authenticated-agent.md) | read | Retrieves the currently authenticated agent from Freshdesk. |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of agents from Freshdesk. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Freshdesk. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Freshdesk. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Freshdesk by ID. |
| [List Companies](actions/list-companies.md) | read | Retrieves a list of companies from Freshdesk. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Freshdesk. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Freshdesk. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Freshdesk by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Freshdesk. |
| [Soft Delete a Contact](actions/soft-delete-a-contact.md) | delete | Deletes a contact from Freshdesk without permanently removing it. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Freshdesk. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a note on a Freshdesk ticket. |
| [Create Reply](actions/create-reply.md) | create | Creates a reply to a Freshdesk ticket. |
| [List Ticket Conversations](actions/list-ticket-conversations.md) | read | Retrieves ticket conversations from Freshdesk by ticket ID. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in Freshdesk. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Freshdesk. |
| [Delete Ticket](actions/delete-ticket.md) | delete | Deletes an existing ticket from Freshdesk. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from Freshdesk by ID. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves a list of tickets from Freshdesk. |
| [Search Tickets](actions/search-tickets.md) | read | Finds tickets in Freshdesk by query. |
| [Update Ticket](actions/update-ticket.md) | update | Updates an existing ticket in Freshdesk. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Time Entries](actions/list-ticket-time-entries.md) | read | Retrieves time entries for a Freshdesk ticket. |

