# Hiboutik: List Products Returned

Retrieves returned products for a specific date in Hiboutik.

```
POST https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-products-returned/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hiboutik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-products-returned/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-products-returned/run', {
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
| `day` | string | no | The numeric day. |
| `month` | string | no | The numeric month. |
| `storeId` | string | no | The Hiboutik store id. |
| `year` | string | no | The four-digit year. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "productId": 1,
      "productModel": "string",
      "quantity": "string",
      "total": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `productId` | number |  |
| `productModel` | string |  |
| `quantity` | string |  |
| `total` | string |  |

## Native endpoint

Through the native Hiboutik API, this operation is `GET /products_returned/:store_id/:year/:month/:day` (base URL `https://mindcloudhiboutik20260402.hiboutik.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-products-returned.md) for the provider-specific parameters and requirements.

