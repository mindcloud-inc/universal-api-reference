# Bolna: Get User Details

Retrieves your Bolna account details and usage limits.

```
POST https://connect.mindcloud.co/v2/universal/apps/bolna/actions/get-user-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bolna `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bolna/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bolna/actions/get-user-details/run', {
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
      "bypassCompliance": true,
      "concurrency": {},
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "pricing": {},
      "tierPlan": "string",
      "wallet": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bypassCompliance` | boolean |  |
| `concurrency` | object |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `pricing` | object |  |
| `tierPlan` | string |  |
| `wallet` | number |  |

## Native endpoint

Through the native Bolna API, this operation is `GET /user/me` (base URL `https://api.bolna.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-details.md) for the provider-specific parameters and requirements.

