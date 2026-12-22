# Reflect: List Books

Retrieves books from a graph in Reflect.

```
POST https://connect.mindcloud.co/v2/universal/apps/reflect/actions/list-books/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reflect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reflect/actions/list-books/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "graphId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reflect/actions/list-books/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "graphId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `graphId` | list<string> | yes | Your graph identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asin": "string",
      "authors": [
        "string"
      ],
      "id": "string",
      "notes": [
        {}
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asin` | string |  |
| `authors` | array<string> |  |
| `id` | string |  |
| `notes` | array<object> |  |
| `title` | string |  |

## Native endpoint

Through the native Reflect API, this operation is `GET /graphs/:graphId/books` (base URL `https://reflect.app/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-books.md) for the provider-specific parameters and requirements.

