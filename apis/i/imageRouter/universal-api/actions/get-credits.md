# ImageRouter: Get Credits



```
POST https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/get-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ImageRouter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/get-credits/run', {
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
      "credit_usage": "string",
      "remaining_credits": "string",
      "total_deposits": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credit_usage` | string | Total credit usage. |
| `remaining_credits` | string | Remaining account credits. |
| `total_deposits` | string | Total completed deposits. |

## Native endpoint

Through the native ImageRouter API, this operation is `GET /v1/credits` (base URL `https://api.imagerouter.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credits.md) for the provider-specific parameters and requirements.

