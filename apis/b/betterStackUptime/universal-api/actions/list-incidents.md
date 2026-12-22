# Better Stack Uptime: List Incidents

Retrieves incidents from Better Stack Uptime.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/list-incidents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Stack Uptime `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/list-incidents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/list-incidents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamName` | string | no | Filter incidents for a specific Better Stack team when using a global API token. |
| `from` | string | no | Return incidents from this date (YYYY-MM-DD). |
| `to` | string | no | Return incidents until this date (YYYY-MM-DD). |
| `monitorId` | string | no | Filter incidents for a specific monitor. |
| `heartbeatId` | string | no | Filter incidents for a specific heartbeat. |
| `resolved` | boolean | no | Filter to resolved or unresolved incidents. |
| `acknowledged` | boolean | no | Filter to acknowledged or unacknowledged incidents. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Better Stack Uptime API returns.

## Native endpoint

Through the native Better Stack Uptime API, this operation is `GET /v3/incidents` (base URL `https://uptime.betterstack.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-incidents.md) for the provider-specific parameters and requirements.

