# <img src="https://images.mindcloud.co/apps/icons/help-space_1775823400690.png" alt="HelpSpace logo" width="28" height="28"> HelpSpace: Universal API

HelpSpace is a customer support platform API for tickets, ticket messages, customers, scrum tasks, knowledge-base docs, tags, reports, and webhook configuration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/helpSpace/latest
- **Category:** Support / Ticketing
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mindcloudstage0.helpspace.com
- **Vendor API docs:** https://documentation.helpspace.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tickets](actions/list-tickets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpSpace/actions/list-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment Media](actions/get-attachment-media.md) | read | Retrieves attachment media from HelpSpace. |

### Channels Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channels Report](actions/get-channels-report.md) | read | Retrieves a channels report from HelpSpace. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in HelpSpace. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes a customer from HelpSpace. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from HelpSpace. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from HelpSpace. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in HelpSpace. |

### Customer Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Avatar](actions/get-customer-avatar.md) | read | Retrieves a customer avatar from HelpSpace. |
| [Update Customer Avatar](actions/update-customer-avatar.md) | update | Updates a customer avatar in HelpSpace. |

### Docs Article

| Action | Operation | Description |
| --- | --- | --- |
| [Get Docs Article](actions/get-docs-article.md) | read | Retrieves a docs article from HelpSpace. |
| [List Docs Articles](actions/list-docs-articles.md) | read | Retrieves docs articles from HelpSpace. |

### Docs Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Docs Categories](actions/list-docs-categories.md) | read | Retrieves docs categories from HelpSpace. |

### Docs Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Docs Sites](actions/list-docs-sites.md) | read | Retrieves docs sites from HelpSpace. |

### Inline Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inline Media](actions/get-inline-media.md) | read | Retrieves inline media from HelpSpace. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Message](actions/create-ticket-message.md) | create | Creates a ticket message in HelpSpace. |
| [Get Ticket Message](actions/get-ticket-message.md) | read | Retrieves a ticket message from HelpSpace. |
| [List Ticket Messages](actions/list-ticket-messages.md) | read | Retrieves messages for a HelpSpace ticket. |

### Performance Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Performance Report](actions/get-performance-report.md) | read | Retrieves a performance report from HelpSpace. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in HelpSpace. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes a tag from HelpSpace. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from HelpSpace. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from HelpSpace. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in HelpSpace. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in HelpSpace. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from HelpSpace. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from HelpSpace. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from HelpSpace. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in HelpSpace. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in HelpSpace. |
| [Delete Ticket](actions/delete-ticket.md) | delete | Deletes a ticket from HelpSpace. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from HelpSpace. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from HelpSpace. |
| [Update Ticket](actions/update-ticket.md) | update | Updates an existing ticket in HelpSpace. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves the webhook from HelpSpace. |
| [Update Webhook](actions/update-webhook.md) | update | Updates the webhook in HelpSpace. |

### Webhook Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Logs](actions/list-webhook-logs.md) | read | Retrieves webhook logs from HelpSpace. |

