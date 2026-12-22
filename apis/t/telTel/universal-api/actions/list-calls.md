# TelTel: List Calls

Retrieves calls from your TelTel account.

```
POST https://connect.mindcloud.co/v2/universal/apps/telTel/actions/list-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TelTel `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/telTel/actions/list-calls/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/telTel/actions/list-calls/run', {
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
      "callId": "string",
      "cost": 1,
      "direction": "string",
      "durationSec": 1,
      "starttime": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "stoptime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callId` | string |  |
| `cost` | number |  |
| `direction` | string |  |
| `durationSec` | number |  |
| `starttime` | date |  |
| `status` | string |  |
| `stoptime` | date |  |

## Native endpoint

Through the native TelTel API, this operation is `GET /calls` (base URL `https://api.teltel.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-calls.md) for the provider-specific parameters and requirements.

