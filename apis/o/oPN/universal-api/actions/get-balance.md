# OPN: Get Balance

Retrieves account balance details from OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-balance/run', {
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
      "at": "string",
      "created_at": "string",
      "currency": "string",
      "livemode": true,
      "location": "string",
      "object": "string",
      "on_hold": 1,
      "reserve": 1,
      "total": 1,
      "transferable": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `at` | string |  |
| `created_at` | string |  |
| `currency` | string |  |
| `livemode` | boolean |  |
| `location` | string |  |
| `object` | string |  |
| `on_hold` | number |  |
| `reserve` | number |  |
| `total` | number |  |
| `transferable` | number |  |

## Native endpoint

Through the native OPN API, this operation is `GET /balance` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-balance.md) for the provider-specific parameters and requirements.

