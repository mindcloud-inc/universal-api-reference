# JoggAI: List Public Avatars



```
POST https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-public-avatars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JoggAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-public-avatars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-public-avatars/run', {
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
      "age": "string",
      "aspectRatio": 1,
      "coverUrl": "https://example.com",
      "gender": "string",
      "id": 1,
      "name": "Ava Chen",
      "style": "string",
      "videoUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | string |  |
| `aspectRatio` | number |  |
| `coverUrl` | string |  |
| `gender` | string |  |
| `id` | number |  |
| `name` | string |  |
| `style` | string |  |
| `videoUrl` | string |  |

## Native endpoint

Through the native JoggAI API, this operation is `GET /v2/avatars/public` (base URL `https://api.jogg.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-public-avatars.md) for the provider-specific parameters and requirements.

