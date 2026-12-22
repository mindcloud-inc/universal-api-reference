# Beyond Presence: List Calls

Retrieves agent-managed calls from Beyond Presence.

```
POST https://connect.mindcloud.co/v2/universal/apps/beyondPresence/actions/list-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beyond Presence `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beyondPresence/actions/list-calls/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beyondPresence/actions/list-calls/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "agentId": "string",
      "endedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "startedAt": "2026-05-07T12:00:00.000Z",
      "tags": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentId` | string | ID of the agent managing the call. |
| `endedAt` | date | Call end time in ISO 8601 format when available. |
| `id` | string | Unique identifier of the call. |
| `startedAt` | date | Call start time in ISO 8601 format. |
| `tags` | object | Tags attached to the call. |

## Native endpoint

Through the native Beyond Presence API, this operation is `GET /v1/calls` (base URL `https://api.bey.dev`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-calls.md) for the provider-specific parameters and requirements.

