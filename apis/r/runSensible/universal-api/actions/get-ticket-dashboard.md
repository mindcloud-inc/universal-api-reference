# RunSensible: Get Ticket Dashboard



```
POST https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/get-ticket-dashboard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RunSensible `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/get-ticket-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/get-ticket-dashboard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "close": 1,
      "open": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `close` | number |  |
| `open` | number |  |
| `total` | number |  |

## Native endpoint

Through the native RunSensible API, this operation is `GET /api/Report/GetTicketDashboard` (base URL `https://app.runsensible.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket-dashboard.md) for the provider-specific parameters and requirements.

