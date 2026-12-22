# SalesDrive: List Product Arrivals

Retrieves product arrival records from SalesDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesDrive/actions/list-product-arrivals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesDrive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesDrive/actions/list-product-arrivals/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesDrive/actions/list-product-arrivals/run', {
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
      "comment": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "date": "2026-05-07T12:00:00.000Z",
      "documentItems": [
        {}
      ],
      "formId": 1,
      "id": 1,
      "inventoryId": 1,
      "organization": {},
      "responsibleId": 1,
      "sourceStockId": 1,
      "stockId": 1,
      "totalCount": 1,
      "totalSum": 1,
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `createdAt` | date |  |
| `date` | date |  |
| `documentItems` | array<object> |  |
| `formId` | number |  |
| `id` | number |  |
| `inventoryId` | number |  |
| `organization` | object |  |
| `responsibleId` | number |  |
| `sourceStockId` | number |  |
| `stockId` | number |  |
| `totalCount` | number |  |
| `totalSum` | number |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `userId` | number |  |

## Native endpoint

Through the native SalesDrive API, this operation is `GET /api/arrival-product/list/` (base URL `https://{{credentials.account}}.salesdrive.me`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-product-arrivals.md) for the provider-specific parameters and requirements.

