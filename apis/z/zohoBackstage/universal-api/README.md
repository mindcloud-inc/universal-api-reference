# <img src="https://images.mindcloud.co/apps/icons/zoho-backstage_1773958706229.png" alt="Zoho Backstage logo" width="28" height="28"> Zoho Backstage: Universal API

Manage Zoho Backstage portals, events, members, speakers, agendas, sessions, attendees, orders, ticket classes, webhooks, and exhibitors through the official Zoho Backstage API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoBackstage/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://backstage.zoho.com/
- **Vendor API docs:** https://www.zoho.com/backstage/api/v3/introduction.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Portals](actions/list-portals.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/list-portals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [List Attendees](actions/list-attendees.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Exhibitors](actions/list-exhibitors.md) | read |  |
| [List Sponsors](actions/list-sponsors.md) | read |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create |  |
| [Delete Event](actions/delete-event.md) | delete |  |
| [List Events](actions/list-events.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agenda](actions/create-agenda.md) | create |  |
| [List Agendas](actions/list-agendas.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create |  |
| [List Sessions](actions/list-sessions.md) | read |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Classes](actions/list-ticket-classes.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speaker](actions/create-speaker.md) | create |  |
| [List Event Members](actions/list-event-members.md) | read |  |
| [List Portal Members](actions/list-portal-members.md) | read |  |
| [List Speakers](actions/list-speakers.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Webhook](actions/create-event-webhook.md) | create |  |
| [Create Portal Webhook](actions/create-portal-webhook.md) | create |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Portals](actions/list-portals.md) | read |  |

