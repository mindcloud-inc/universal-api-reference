# <img src="https://images.mindcloud.co/apps/icons/rubitime_1776802593786.png" alt="Rubitime logo" width="28" height="28"> Rubitime: Universal API

Rubitime is an online appointment scheduling and booking service for service businesses. Its API supports managing appointment records and checking available booking times.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rubitime/latest
- **Category:** Productivity / Scheduling
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rubitime.ru/
- **Vendor API docs:** https://rubitime.ru/faq/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Record](actions/get-record.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rubitime/actions/get-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (5)

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in Rubitime. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from Rubitime. |
| [Remove Record](actions/remove-record.md) | delete | Deletes an existing record from Rubitime. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in Rubitime. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves booking dates and times from Rubitime. |

