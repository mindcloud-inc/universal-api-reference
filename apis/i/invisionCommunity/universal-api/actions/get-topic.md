# Invision Community: Get Topic



```
POST https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-topic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invision Community `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-topic/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-topic/run', {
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
| `id` | string | yes | The topic identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "posts": 1,
      "title": "string",
      "url": "https://example.com",
      "views": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Topic identifier. |
| `posts` | number | Post count in the topic. |
| `title` | string | Topic title. |
| `url` | string | Absolute URL to the topic. |
| `views` | number | View count for the topic. |

## Native endpoint

Through the native Invision Community API, this operation is `GET /forums/topics/:id` (base URL `{{credentials.communityBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-topic.md) for the provider-specific parameters and requirements.

