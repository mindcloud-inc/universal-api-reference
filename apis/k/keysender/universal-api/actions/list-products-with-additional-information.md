# Keysender: List Products With Additional Information

Retrieves products with additional information from Keysender.

```
POST https://connect.mindcloud.co/v2/universal/apps/keysender/actions/list-products-with-additional-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Keysender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keysender/actions/list-products-with-additional-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keysender/actions/list-products-with-additional-information/run', {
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
      "docs": [
        {}
      ],
      "itemsPerPage": 1,
      "page": 1,
      "total": 1,
      "totalAll": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `docs` | array<object> | Catalog products returned for the current page. |
| `itemsPerPage` | number | Number of products returned per page. |
| `page` | number | Current result page. |
| `total` | number | Total number of products in the current result set. |
| `totalAll` | number | Total number of products across the catalog. |

## Native endpoint

Through the native Keysender API, this operation is `GET /catalog/products` (base URL `https://panel.keysender.co.uk/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-products-with-additional-information.md) for the provider-specific parameters and requirements.

