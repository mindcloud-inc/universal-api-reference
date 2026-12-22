# ChargeBee: List Unbilled Charges

Retrieves unbilled charges from ChargeBee.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-unbilled-charges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeBee `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-unbilled-charges/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-unbilled-charges/run', {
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
      "amount": 1,
      "currency_code": "string",
      "customer_id": "string",
      "date_from": 1,
      "date_to": 1,
      "id": "string",
      "object": "string",
      "subscription_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `currency_code` | string |  |
| `customer_id` | string |  |
| `date_from` | number |  |
| `date_to` | number |  |
| `id` | string |  |
| `object` | string |  |
| `subscription_id` | string |  |

## Native endpoint

Through the native ChargeBee API, this operation is `GET unbilled_charges` (base URL `https://{{credentials.baseUrl}}.chargebee.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-unbilled-charges.md) for the provider-specific parameters and requirements.

