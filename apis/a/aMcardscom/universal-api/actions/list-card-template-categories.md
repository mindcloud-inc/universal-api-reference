# AMcards.com: List Card Template Categories

Retrieves card template categories from AMcards.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-card-template-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AMcards.com `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-card-template-categories/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-card-template-categories/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parentId` | number | no | Filter categories by parent category ID. |
| `parentTitleContains` | string | no | Filter categories by partial parent-title match. |
| `titleContains` | string | no | Filter categories by partial title match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "parent": "string",
      "priority": 1,
      "resourceUri": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `parent` | string |  |
| `priority` | number |  |
| `resourceUri` | string |  |
| `title` | string |  |

## Native endpoint

Through the native AMcards.com API, this operation is `GET /category/` (base URL `https://amcards.com/.api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-card-template-categories.md) for the provider-specific parameters and requirements.

