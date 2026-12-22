# Longreads: Get Post Type Index

Retrieves post type definitions from Longreads.

```
POST https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-post-type-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Longreads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-post-type-index/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-post-type-index/run', {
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
      "description": "string",
      "hierarchical": true,
      "name": "Ava Chen",
      "rest_base": "string",
      "slug": "string",
      "viewable": true,
      "visibility": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `hierarchical` | boolean |  |
| `name` | string |  |
| `rest_base` | string |  |
| `slug` | string |  |
| `viewable` | boolean |  |
| `visibility` | object |  |

## Native endpoint

Through the native Longreads API, this operation is `GET /wp/v2/types` (base URL `https://longreads.com/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post-type-index.md) for the provider-specific parameters and requirements.

