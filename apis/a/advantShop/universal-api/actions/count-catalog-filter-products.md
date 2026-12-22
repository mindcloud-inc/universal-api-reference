# AdvantShop: Count Catalog Filter Products

Retrieves the product count for a catalog filter in AdvantShop.

```
POST https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/count-catalog-filter-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AdvantShop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/count-catalog-filter-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/count-catalog-filter-products/run', {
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
      "count": 1,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native AdvantShop API, this operation is `POST /catalog/filtercount` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-catalog-filter-products.md) for the provider-specific parameters and requirements.

