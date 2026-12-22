# ShopWired: List active brands

Retrieves active brands from ShopWired.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/list-brands/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShopWired `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/list-brands/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/list-brands/run', {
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
      "active": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "featured": true,
      "id": 1,
      "image": {
        "url": "https://example.com"
      },
      "slug": "string",
      "sortOrder": 1,
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `createdAt` | date |  |
| `description` | string |  |
| `featured` | boolean |  |
| `id` | number |  |
| `image.url` | string |  |
| `slug` | string |  |
| `sortOrder` | number |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native ShopWired API, this operation is `GET /brands` (base URL `https://api.ecommerceapi.uk/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-brands.md) for the provider-specific parameters and requirements.

