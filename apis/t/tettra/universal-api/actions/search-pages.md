# Tettra: Search Pages

Finds pages in Tettra by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/tettra/actions/search-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tettra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tettra/actions/search-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tettra/actions/search-pages/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Search term. Leave empty to return recent pages. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pages": [
        {
          "category": {
            "id": 1,
            "name": "Ava Chen",
            "url": "https://example.com"
          },
          "content": "string",
          "id": 1,
          "owner": "string",
          "title": "string",
          "updated_at": "2026-05-07T12:00:00.000Z",
          "url": "https://example.com"
        }
      ],
      "query": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pages[].category.id` | number |  |
| `pages[].category.name` | string |  |
| `pages[].category.url` | string |  |
| `pages[].content` | string |  |
| `pages[].id` | number |  |
| `pages[].owner` | string |  |
| `pages[].title` | string |  |
| `pages[].updated_at` | date |  |
| `pages[].url` | string |  |
| `query` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Tettra API, this operation is `GET /teams/85329/search` (base URL `https://app.tettra.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-pages.md) for the provider-specific parameters and requirements.

