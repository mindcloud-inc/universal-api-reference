# Kiwify: List Balances

Retrieves balances from Kiwify.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/list-balances/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/list-balances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/list-balances/run', {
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
      "available": 1,
      "legal_entity_id": "string",
      "pending": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | number |  |
| `legal_entity_id` | string |  |
| `pending` | number |  |

## Native endpoint

Through the native Kiwify API, this operation is `GET /v1/balance` (base URL `https://public-api.kiwify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-balances.md) for the provider-specific parameters and requirements.

