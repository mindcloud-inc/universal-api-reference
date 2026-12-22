# Starshipit: List Orders (Printed or Unmanifested)



```
POST https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-orders-printed-or-unmanifested/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starshipit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-orders-printed-or-unmanifested/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-orders-printed-or-unmanifested/run', {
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
| `sinceCreatedDate` | date | no | Show shipments created after date in UTC (date-time in RFC3339 format) |
| `status` | string | no | The status of the shipments to return |
| `limit` | string | no | Amount of results (default: 50) (maximum: 250) |
| `page` | string | no | Page to show (default: 1) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "orders": [
        {
          "carrierName": "Ava Chen",
          "carrierServiceCode": "string",
          "country": "string",
          "date": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "orderId": 1,
          "orderNumber": "string",
          "trackingNumbers": [
            "string"
          ]
        }
      ],
      "status": "string",
      "success": true,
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
| `orders[].carrierName` | string |  |
| `orders[].carrierServiceCode` | string |  |
| `orders[].country` | string |  |
| `orders[].date` | date |  |
| `orders[].name` | string |  |
| `orders[].orderId` | number |  |
| `orders[].orderNumber` | string |  |
| `orders[].trackingNumbers` | array<string> |  |
| `status` | string |  |
| `success` | boolean |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Starshipit API, this operation is `GET /orders/shipments` (base URL `https://api.starshipit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders-printed-or-unmanifested.md) for the provider-specific parameters and requirements.

