# Emporix Commerce Engine: Search Categories

Finds categories in Emporix Commerce Engine by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/search-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/search-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/search-categories/run', {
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
      "code": "string",
      "description": "string",
      "id": "string",
      "localizedDescription": {},
      "localizedName": {},
      "media": [
        {}
      ],
      "metadata": {},
      "name": "Ava Chen",
      "parentId": "string",
      "position": 1,
      "published": true,
      "supercategoriesIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `description` | string |  |
| `id` | string |  |
| `localizedDescription` | object |  |
| `localizedName` | object |  |
| `media` | array<object> |  |
| `metadata` | object |  |
| `name` | string |  |
| `parentId` | string |  |
| `position` | number |  |
| `published` | boolean |  |
| `supercategoriesIds` | array<string> |  |

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `POST /category/{{credentials.tenantId}}/categories/search` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-categories.md) for the provider-specific parameters and requirements.

