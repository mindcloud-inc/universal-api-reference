# Level: List Alerts

Retrieves a list of alerts from Level.

```
POST https://connect.mindcloud.co/v2/universal/apps/level/actions/list-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Level `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/level/actions/list-alerts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/level/actions/list-alerts/run', {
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
      "data": [
        {
          "deviceHostname": "Ava Chen",
          "deviceId": "string",
          "id": "string",
          "isResolved": true,
          "name": "Ava Chen",
          "severity": "string",
          "startedAt": "string"
        }
      ],
      "hasMore": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].deviceHostname` | string |  |
| `data[].deviceId` | string |  |
| `data[].id` | string |  |
| `data[].isResolved` | boolean |  |
| `data[].name` | string |  |
| `data[].severity` | string |  |
| `data[].startedAt` | string |  |
| `hasMore` | boolean |  |

## Native endpoint

Through the native Level API, this operation is `GET /alerts` (base URL `https://api.level.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-alerts.md) for the provider-specific parameters and requirements.

