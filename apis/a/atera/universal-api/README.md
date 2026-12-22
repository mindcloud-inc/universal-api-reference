# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-16-at-16_1773689174304.png" alt="Atera logo" width="28" height="28"> Atera: Universal API

Monitor endpoints, manage tickets, customers, contacts, and alerts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/atera/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.atera.com
- **Vendor API docs:** https://app.atera.com/apidocs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get account info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get account info](actions/get-account-info.md) | read | Retrieves account details from Atera. |

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Find agents](actions/find-agents.md) | read | Finds agents in Atera. |
| [Find agents for customer](actions/find-agents-for-customer.md) | read | Finds agents in Atera for a specific customer. |
| [Get agent](actions/get-agent.md) | read | Retrieves an agent from Atera by ID. |

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Create alert](actions/create-alert.md) | create | Creates an alert in Atera. |
| [Find alerts](actions/find-alerts.md) | read | Finds alerts in Atera. |
| [Get alert](actions/get-alert.md) | read | Retrieves an alert from Atera by ID. |
| [Resolve alert](actions/resolve-alert.md) | update | Updates an existing alert in Atera as resolved. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create contact](actions/create-contact.md) | create | Creates a contact in Atera. |
| [Find contacts](actions/find-contacts.md) | read | Finds contacts in Atera. |
| [Get contact](actions/get-contact.md) | read | Retrieves a contact from Atera by ID. |
| [Update contact](actions/update-contact.md) | update | Updates an existing contact in Atera. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create customer](actions/create-customer.md) | create | Creates a customer in Atera. |
| [Find customers](actions/find-customers.md) | read | Finds customers in Atera. |
| [Get customer](actions/get-customer.md) | read | Retrieves a customer from Atera by ID. |
| [Update customer](actions/update-customer.md) | update | Updates an existing customer in Atera. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create ticket](actions/create-ticket.md) | create | Creates a ticket in Atera. |
| [Find modified tickets](actions/find-modified-tickets.md) | read | Finds recently modified tickets in Atera. |
| [Find tickets](actions/find-tickets.md) | read | Finds tickets in Atera. |
| [Get ticket](actions/get-ticket.md) | read | Retrieves a ticket from Atera by ID. |
| [Update ticket](actions/update-ticket.md) | update | Updates an existing ticket in Atera. |

### Ticket Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Find ticket attachments](actions/find-ticket-attachments.md) | read | Finds attachments for a specific Atera ticket. |

### Ticket Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add ticket comment](actions/add-ticket-comment.md) | create | Creates a comment on a specific Atera ticket. |
| [Find ticket comments](actions/find-ticket-comments.md) | read | Finds comments for a specific Atera ticket. |

