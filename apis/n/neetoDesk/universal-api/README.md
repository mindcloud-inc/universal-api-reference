# <img src="https://images.mindcloud.co/apps/icons/id-d1xuk-c6n-logos_1777047784863.jpeg" alt="NeetoDesk logo" width="28" height="28"> NeetoDesk: Universal API

Manage NeetoDesk tickets, comments, reports, and team members

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/neetoDesk/latest
- **Category:** Support / Ticketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.neeto.com/neetodesk
- **Vendor API docs:** https://apidocs.neetodesk.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Team Members](actions/list-team-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neetoDesk/actions/list-team-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (19)

### Agent Performance Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Performance Report](actions/get-agent-performance-report.md) | read |  |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [Get Comment](actions/get-comment.md) | read |  |
| [List Comments](actions/list-comments.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |

### Customer Satisfaction Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Satisfaction Report](actions/get-customer-satisfaction-report.md) | read |  |

### Draft Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Comment](actions/create-draft-comment.md) | create |  |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Team Members](actions/add-team-members.md) | create |  |
| [Get Team Member Details](actions/get-team-member-details.md) | read |  |
| [List Team Members](actions/list-team-members.md) | read |  |
| [Remove Team Member](actions/remove-team-member.md) | delete |  |
| [Update Team Member](actions/update-team-member.md) | update |  |

### Team Performance Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Performance Report](actions/get-team-performance-report.md) | read |  |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create |  |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [List Tickets](actions/list-tickets.md) | read |  |
| [Update Ticket](actions/update-ticket.md) | update |  |

### Ticket Volume Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Volume Report](actions/get-ticket-volume-report.md) | read |  |

### Ticket Volume Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Volume Time Series](actions/get-ticket-volume-time-series.md) | read |  |

