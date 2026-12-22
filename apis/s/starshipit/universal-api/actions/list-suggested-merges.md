# Starshipit: List Suggested Merges



```
POST https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-suggested-merges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starshipit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-suggested-merges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-suggested-merges/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | string | no | (default: 50, min: 1, max: 250) |
| `page` | string | no | default: 1 |

## Response

```json
{
  "success": true,
  "data": [
    {
      "orders": [
        {
          "orders": [
            {
              "city": "string",
              "contact": "string",
              "country": "string",
              "orderDate": "2026-05-07T12:00:00.000Z",
              "orderId": 1,
              "orderNumber": "string",
              "postcode": "string",
              "state": "string",
              "street": "string",
              "suburb": "string"
            }
          ],
          "primaryOrderId": 1
        }
      ],
      "success": true,
      "total": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `orders` | array<object> |  |
| `orders[].orders` | array<object> |  |
| `orders[].orders[].city` | string |  |
| `orders[].orders[].contact` | string |  |
| `orders[].orders[].country` | string |  |
| `orders[].orders[].orderDate` | date |  |
| `orders[].orders[].orderId` | number |  |
| `orders[].orders[].orderNumber` | string |  |
| `orders[].orders[].postcode` | string |  |
| `orders[].orders[].state` | string |  |
| `orders[].orders[].street` | string |  |
| `orders[].orders[].suburb` | string |  |
| `orders[].primaryOrderId` | number |  |
| `success` | boolean |  |
| `total` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Starshipit API, this operation is `GET /orders/mergeable` (base URL `https://api.starshipit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-suggested-merges.md) for the provider-specific parameters and requirements.

