# <img src="https://images.mindcloud.co/apps/icons/jitbit-helpdesk_1775508260175.png" alt="Jitbit Helpdesk logo" width="28" height="28"> Jitbit Helpdesk: Universal API

Jitbit Helpdesk provides ticketing, user, company, knowledge base, automation rule, and asset management APIs for support operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jitbitHelpdesk/latest
- **Category:** Support / Ticketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.jitbit.com/helpdesk/
- **Vendor API docs:** https://www.jitbit.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Attachment](actions/get-attachment.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (20)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment](actions/get-attachment.md) | read |  |
| [List Attachments](actions/list-attachments.md) | read |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read |  |

### Category Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields for Category](actions/list-custom-fields-for-category.md) | read |  |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read |  |

### Comment Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Comment Templates](actions/list-comment-templates.md) | read |  |

### Linked Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Linked Tickets](actions/list-linked-tickets.md) | read |  |

### Parent Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Parent Ticket](actions/get-parent-ticket.md) | read |  |

### Priority

| Action | Operation | Description |
| --- | --- | --- |
| [List Priorities](actions/list-priorities.md) | read |  |

### Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stats](actions/get-stats.md) | read |  |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscribers](actions/list-subscribers.md) | read |  |

### Subticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Subtickets](actions/list-subtickets.md) | read |  |

### Technician

| Action | Operation | Description |
| --- | --- | --- |
| [List Techs for Category](actions/list-techs-for-category.md) | read |  |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [List Tickets](actions/list-tickets.md) | read |  |

### Ticket Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Custom Fields](actions/list-ticket-custom-fields.md) | read |  |

### Ticket Integration Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Integration Data](actions/get-ticket-integration-data.md) | read |  |

### Ticket Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Tickets](actions/search-tickets.md) | read |  |

### Time Spent Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Spent Log](actions/list-time-spent-log.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |

