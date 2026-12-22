# LinkupAPI: Get Credits Balance

Retrieves your current credits balance from LinkupAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/get-credits-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkupAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/get-credits-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/get-credits-balance/run', {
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
      "balance": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number | The number of credits remaining in the Linkup account. |

## Native endpoint

Through the native LinkupAPI API, this operation is `GET /credits/balance` (base URL `https://api.linkup.so/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credits-balance.md) for the provider-specific parameters and requirements.

