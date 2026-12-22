# Cogmento CRM: List Products



```
POST https://connect.mindcloud.co/v2/universal/apps/cogmentoCRM/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cogmento CRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cogmentoCRM/actions/list-products/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cogmentoCRM/actions/list-products/run', {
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
      "accountId": "string",
      "acl": [
        {}
      ],
      "category": "string",
      "cost": 1,
      "createdAt": "string",
      "createdBy": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "description": "string",
      "id": "string",
      "inventory": 1,
      "lastModified": "string",
      "listPrice": 1,
      "name": "Ava Chen",
      "private": true,
      "rating": 1,
      "salePrice": 1,
      "sku": "string",
      "tags": [
        {}
      ],
      "templateId": "string",
      "wholesalePrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `acl` | array<object> |  |
| `category` | string |  |
| `cost` | number |  |
| `createdAt` | string |  |
| `createdBy.email` | string |  |
| `createdBy.id` | string |  |
| `createdBy.name` | string |  |
| `description` | string |  |
| `id` | string |  |
| `inventory` | number |  |
| `lastModified` | string |  |
| `listPrice` | number |  |
| `name` | string |  |
| `private` | boolean |  |
| `rating` | number |  |
| `salePrice` | number |  |
| `sku` | string |  |
| `tags` | array<object> |  |
| `templateId` | string |  |
| `wholesalePrice` | number |  |

## Native endpoint

Through the native Cogmento CRM API, this operation is `GET /products/` (base URL `https://api.freecrm.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

