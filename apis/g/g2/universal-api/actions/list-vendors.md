# G2: List Vendors

Retrieves vendors from G2.

```
POST https://connect.mindcloud.co/v2/universal/apps/g2/actions/list-vendors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a G2 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/g2/actions/list-vendors/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/g2/actions/list-vendors/run', {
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
      "attributes": {
        "companyWebsite": "string",
        "description": "string",
        "name": "Ava Chen",
        "publicProductsCount": 1,
        "slug": "string",
        "updatedAt": "string"
      },
      "id": "string",
      "relationships": {
        "products": {
          "data": [
            {
              "id": "string",
              "type": "string"
            }
          ]
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.companyWebsite` | string |  |
| `attributes.description` | string |  |
| `attributes.name` | string |  |
| `attributes.publicProductsCount` | number |  |
| `attributes.slug` | string |  |
| `attributes.updatedAt` | string |  |
| `id` | string |  |
| `relationships.products.data[].id` | string |  |
| `relationships.products.data[].type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native G2 API, this operation is `GET /api/v2/vendors` (base URL `https://data.g2.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vendors.md) for the provider-specific parameters and requirements.

