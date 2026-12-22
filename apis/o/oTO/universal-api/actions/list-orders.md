# OTO: List Orders

Retrieves a list of orders from OTO.

```
POST https://connect.mindcloud.co/v2/universal/apps/oTO/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OTO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oTO/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oTO/actions/list-orders/run', {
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
| `perPage` | number | no | Maximum number of orders to return per page. |
| `page` | number | no | Page number to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPage": 1,
      "orders": [
        {}
      ],
      "perPage": 1,
      "success": true,
      "totalCount": 1,
      "totalPage": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `orders` | array<object> |  |
| `perPage` | number |  |
| `success` | boolean |  |
| `totalCount` | number |  |
| `totalPage` | number |  |

## Native endpoint

Through the native OTO API, this operation is `GET /orders` (base URL `https://api.tryoto.com/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

