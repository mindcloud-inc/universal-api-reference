# <img src="https://images.mindcloud.co/apps/icons/planerka_1776784585921.png" alt="Planerka logo" width="28" height="28"> Planerka: Universal API

Planerka is an online scheduling and booking platform for experts, with meeting types, booking pages, reminders, and event visibility through a small token-authenticated REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/planerka/latest
- **Category:** Productivity / Scheduling
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://planerka.app
- **Vendor API docs:** https://help.planerka.app/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API status](actions/get-api-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planerka/actions/get-api-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get API status](actions/get-api-status.md) | read | Retrieves API status from Planerka. |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [List events by date](actions/list-events-by-date.md) | read | Retrieves events from Planerka for a specific date. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List meeting types](actions/list-meeting-types.md) | read | Retrieves meeting types from Planerka. |

