# Framework360: List Order



```
POST https://connect.mindcloud.co/v2/universal/apps/framework360/actions/orders-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Framework360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/framework360/actions/orders-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/framework360/actions/orders-list/run', {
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
| `seller` | string | no | Seller identifier. |
| `orderId` | number | no | Specific order ID to filter by. |
| `customerId` | number | no | Customer ID to filter orders by. |
| `page` | number | no | Results page number. |
| `dateRange` | string | no | Date range filter. |
| `sortOrder` | string | no | Sort order direction. |
| `limit` | number | no | Maximum number of items per page. |
| `amount` | number | no | Order amount filter. |
| `query` | string | no | Free-text search term. |
| `statuses[]` | array<string> | no | Order statuses to filter by. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Framework360 API returns.

## Native endpoint

Through the native Framework360 API, this operation is `GET orders/list` (base URL `https://mindcloudstage0.framework360.site/m/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/orders-list.md) for the provider-specific parameters and requirements.

