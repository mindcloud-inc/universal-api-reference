# ChargeBee: List Payment Sources

Retrieves payment sources from ChargeBee.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-payment-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeBee `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-payment-sources/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-payment-sources/run', {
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
      "card": {},
      "created_at": 1,
      "customer_id": "string",
      "id": "string",
      "object": "string",
      "status": "string",
      "type": "string",
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `card` | object |  |
| `created_at` | number |  |
| `customer_id` | string |  |
| `id` | string |  |
| `object` | string |  |
| `status` | string |  |
| `type` | string |  |
| `updated_at` | number |  |

## Native endpoint

Through the native ChargeBee API, this operation is `GET payment_sources` (base URL `https://{{credentials.baseUrl}}.chargebee.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payment-sources.md) for the provider-specific parameters and requirements.

