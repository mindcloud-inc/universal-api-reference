# <img src="https://images.mindcloud.co/apps/icons/team-up_1773670692454.png" alt="TeamUp logo" width="28" height="28"> TeamUp: Universal API

Manage calendar events and scheduling

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teamUp/latest
- **Category:** Productivity / Scheduling
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://teamup.com/
- **Vendor API docs:** https://apidocs.teamup.com/docs/api/f835b6c908790-teamup-com-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Calendar Configuration](actions/get-calendar-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamUp/actions/get-calendar-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in TeamUp. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from TeamUp. |
| [Get Event](actions/get-event.md) | read | Retrieves a single event from TeamUp. |
| [Get Event Page URL](actions/get-event-page-url.md) | read | Retrieves the page URL for a TeamUp event. |
| [List Events](actions/list-events.md) | read | Retrieves events from a TeamUp calendar by date range. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in TeamUp. |

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Configuration](actions/get-calendar-configuration.md) | read | Retrieves configuration for a TeamUp calendar. |

