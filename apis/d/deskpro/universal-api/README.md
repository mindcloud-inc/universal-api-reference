# <img src="https://images.mindcloud.co/apps/icons/deskpro_1774641864444.png" alt="Deskpro logo" width="28" height="28"> Deskpro: Universal API

Deskpro is a help desk and customer support platform for tickets, users, organizations, knowledge content, and agent workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deskpro/latest
- **Category:** Support / Ticketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.deskpro.com
- **Vendor API docs:** https://www.deskpro.com/developers/api-docs/v2.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Approvals

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Approvals](actions/list-ticket-approvals.md) | read | Retrieves a list of ticket approvals from Deskpro. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Log](actions/get-ticket-log.md) | read | Retrieves a ticket log from Deskpro. |
| [List Ticket Logs](actions/list-ticket-logs.md) | read | Retrieves a list of ticket logs from Deskpro. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List Guides](actions/list-guides.md) | read | Retrieves a list of guides from Deskpro. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Message](actions/get-ticket-message.md) | read | Retrieves a ticket message from Deskpro. |
| [List Ticket Messages](actions/list-ticket-messages.md) | read | Retrieves a list of ticket messages from Deskpro. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [List Articles](actions/list-articles.md) | read | Retrieves a list of articles from Deskpro. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization record from Deskpro. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from Deskpro. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket record from Deskpro. |
| [List Organization Tickets](actions/list-organization-tickets.md) | read | Retrieves tickets for an organization in Deskpro. |
| [List Person Tickets](actions/list-person-tickets.md) | read | Retrieves tickets for a person in Deskpro. |
| [List Ticket Filter Tickets](actions/list-ticket-filter-tickets.md) | read | Retrieves tickets from a Deskpro ticket filter. |
| [List Ticket IDs](actions/list-ticket-ids.md) | read | Retrieves a list of ticket IDs from Deskpro. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves a list of tickets from Deskpro. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent record from Deskpro. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Deskpro. |
| [Get Person](actions/get-person.md) | read | Retrieves a person record from Deskpro. |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of agents from Deskpro. |
| [List Online Agents](actions/list-online-agents.md) | read | Retrieves a list of online agents from Deskpro. |
| [List People](actions/list-people.md) | read | Retrieves a list of people from Deskpro. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Filter](actions/get-ticket-filter.md) | read | Retrieves a ticket filter from Deskpro. |
| [Get Ticket Filter Count](actions/get-ticket-filter-count.md) | read | Retrieves the ticket count for a Deskpro filter. |
| [List Ticket Filters](actions/list-ticket-filters.md) | read | Retrieves a list of ticket filters from Deskpro. |

