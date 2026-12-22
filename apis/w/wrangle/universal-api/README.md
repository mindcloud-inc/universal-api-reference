# <img src="https://images.mindcloud.co/apps/icons/633465cd0ea37505173106fe-logo-1_1774300185577.png" alt="Wrangle logo" width="28" height="28"> Wrangle: Universal API

Manage Wrangle inboxes, tickets, and workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wrangle/latest
- **Category:** Support / Ticketing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wrangle.io
- **Vendor API docs:** https://wrangle.apidocumentation.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Inboxes](actions/get-inboxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbox](actions/get-inbox.md) | read |  |
| [Get Inboxes](actions/get-inboxes.md) | read |  |
| [Update Inbox](actions/update-inbox.md) | update |  |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create |  |
| [Delete Ticket](actions/delete-ticket.md) | delete |  |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [Get Tickets](actions/get-tickets.md) | read |  |
| [Update Ticket](actions/update-ticket.md) | update |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [Get Workflows](actions/get-workflows.md) | read |  |

### Workflow Instance

| Action | Operation | Description |
| --- | --- | --- |
| [Start Workflow](actions/start-workflow.md) | create |  |

