# Discourse: List Category Topics

Retrieves topics from a Discourse category.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-category-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-category-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-category-topics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Numeric Discourse category ID. |
| `slug` | string | yes | Category slug used in the category URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "flair_groups": [
        {}
      ],
      "primary_groups": [
        {}
      ],
      "topic_list": {},
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `flair_groups` | array<object> |  |
| `primary_groups` | array<object> |  |
| `topic_list` | object |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Discourse API, this operation is `GET /c/:slug/:id.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-category-topics.md) for the provider-specific parameters and requirements.

