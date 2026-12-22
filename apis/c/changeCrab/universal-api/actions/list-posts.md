# ChangeCrab: List Posts

Retrieves posts for a changelog from ChangeCrab.

```
POST https://connect.mindcloud.co/v2/universal/apps/changeCrab/actions/list-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChangeCrab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/changeCrab/actions/list-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "e.g. product-updates"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/changeCrab/actions/list-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "e.g. product-updates"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ChangeCrab changelog access ID. Example: `e.g. product-updates`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "announced": true,
      "categories": [
        {}
      ],
      "created_at": "string",
      "creator": 1,
      "draft": true,
      "id": 1,
      "link": "https://example.com",
      "markdown": "string",
      "project": "string",
      "public": true,
      "publish_date": "string",
      "record": "string",
      "summary": "string",
      "team": 1,
      "type": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `announced` | boolean |  |
| `categories` | array<object> |  |
| `created_at` | string |  |
| `creator` | number |  |
| `draft` | boolean |  |
| `id` | number |  |
| `link` | string |  |
| `markdown` | string |  |
| `project` | string |  |
| `public` | boolean |  |
| `publish_date` | string |  |
| `record` | string |  |
| `summary` | string |  |
| `team` | number |  |
| `type` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native ChangeCrab API, this operation is `GET /changelogs/:id/posts` (base URL `https://changecrab.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-posts.md) for the provider-specific parameters and requirements.

