# Socialbu: Add Post to Queue

Adds a post to a specific SocialBu queue.

```
POST https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/add-post-to-queue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socialbu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/add-post-to-queue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/add-post-to-queue/run', {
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
      "accounts": [
        {}
      ],
      "content": "string",
      "id": 1,
      "queue_id": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts` | array<object> |  |
| `content` | string |  |
| `id` | number |  |
| `queue_id` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Socialbu API, this operation is `POST /queues/{id}/posts` (base URL `https://socialbu.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-post-to-queue.md) for the provider-specific parameters and requirements.

