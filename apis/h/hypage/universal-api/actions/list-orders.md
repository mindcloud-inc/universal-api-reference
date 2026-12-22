# Hy.page: List Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/hypage/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hy.page `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hypage/actions/list-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hypage/actions/list-orders/run', {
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
      "amount": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "fulfillmentStatus": "string",
      "id": "string",
      "isTest": true,
      "itemCount": 1,
      "itemsData": {},
      "notes": "string",
      "orderNumber": "string",
      "paymentDate": "2026-05-07T12:00:00.000Z",
      "paymentPlatform": "string",
      "paymentStatus": "string",
      "people": {},
      "peopleId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `fulfillmentStatus` | string |  |
| `id` | string |  |
| `isTest` | boolean |  |
| `itemCount` | number |  |
| `itemsData` | object |  |
| `notes` | string |  |
| `orderNumber` | string |  |
| `paymentDate` | date |  |
| `paymentPlatform` | string |  |
| `paymentStatus` | string |  |
| `people` | object |  |
| `peopleId` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Hy.page API, this operation is `GET /hyax-api/v1/orders` (base URL `https://platform.hyax.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

