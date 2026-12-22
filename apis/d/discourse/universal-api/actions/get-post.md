# Discourse: Get Post

Retrieves a single post from Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/get-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Numeric Discourse post ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions_summary": [
        {}
      ],
      "avatar_template": "string",
      "cooked": "string",
      "created_at": "string",
      "id": 1,
      "post_number": 1,
      "post_url": "https://example.com",
      "raw": "string",
      "topic_id": 1,
      "topic_slug": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions_summary` | array<object> |  |
| `avatar_template` | string |  |
| `cooked` | string |  |
| `created_at` | string |  |
| `id` | number |  |
| `post_number` | number |  |
| `post_url` | string |  |
| `raw` | string |  |
| `topic_id` | number |  |
| `topic_slug` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Discourse API, this operation is `GET /posts/:id.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post.md) for the provider-specific parameters and requirements.

