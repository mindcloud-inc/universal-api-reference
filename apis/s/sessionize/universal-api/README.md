# <img src="https://images.mindcloud.co/apps/icons/sessionize_1778081207608.png" alt="Sessionize logo" width="28" height="28"> Sessionize: Universal API

Read public Sessionize event schedules, sessions, speakers, rooms, categories, and public speaker profile JSON endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sessionize/latest
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sessionize.com
- **Vendor API docs:** https://sessionize.com/playbook/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Event Data](actions/get-all-event-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/get-all-event-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endpointId": "jl4ktls0"
  }
}'
```

## Actions (5)

### Event Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Event Data](actions/get-all-event-data.md) | read | Retrieves all event data from Sessionize. |

### Schedule Day

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedule Days](actions/list-schedule-days.md) | read | Retrieves event schedule days from Sessionize. |

### Session Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Groups](actions/list-session-groups.md) | read | Retrieves grouped event sessions from Sessionize. |

### Speaker

| Action | Operation | Description |
| --- | --- | --- |
| [List Speakers](actions/list-speakers.md) | read | Retrieves event speaker profiles from Sessionize. |

### Speaker Wall Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Speaker Wall](actions/list-speaker-wall.md) | read | Retrieves speaker wall profiles from Sessionize. |

