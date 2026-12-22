# Priority Matrix: List Item Comments

Retrieves comments for a Priority Matrix item.

```
POST https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/list-item-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority Matrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/list-item-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/list-item-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Priority Matrix item ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "id": 1,
      "item": "string",
      "resource_uri": "string",
      "text": "string",
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `id` | number |  |
| `item` | string |  |
| `resource_uri` | string |  |
| `text` | string |  |
| `timestamp` | string |  |

## Native endpoint

Through the native Priority Matrix API, this operation is `GET /api/v1/item/:id/comments` (base URL `https://sync.appfluence.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-item-comments.md) for the provider-specific parameters and requirements.

