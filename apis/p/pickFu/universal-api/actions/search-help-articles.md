# PickFu: Search Help Articles



```
POST https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/search-help-articles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PickFu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/search-help-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/search-help-articles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query for help articles. |
| `page` | number | no | Page number for help article results. |
| `perPage` | number | no | Number of help article results per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "description": "string",
      "id": "string",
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
| `body` | string | Rendered help article body content. |
| `description` | string | Help article summary text. |
| `id` | string | PickFu help article identifier. |
| `title` | string | Help article title. |
| `url` | string | Canonical PickFu help article URL. |

## Native endpoint

Through the native PickFu API, this operation is `GET /help/search` (base URL `https://api.pickfu.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-help-articles.md) for the provider-specific parameters and requirements.

