# <img src="https://images.mindcloud.co/apps/icons/queue-times_1785420732089.png" alt="Queue Times logo" width="28" height="28"> Queue Times: Universal API

Read public theme-park group, park, and live queue-time data. Data provided by Queue-Times.com.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/queueTimes/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Park Queue Times](actions/get-park-queue-times.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/get-park-queue-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (2)

### Park

| Action | Operation | Description |
| --- | --- | --- |
| [List Park Groups and Parks](actions/list-park-groups-and-parks.md) | read |  |

### Ride Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Park Queue Times](actions/get-park-queue-times.md) | read |  |

