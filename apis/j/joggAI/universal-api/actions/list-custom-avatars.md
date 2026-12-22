# JoggAI: List Custom Avatars



```
POST https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-custom-avatars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JoggAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-custom-avatars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-custom-avatars/run', {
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
      "apiOnly": true,
      "avatarStatus": "string",
      "avatarUrl": "https://example.com",
      "coverUrl": "https://example.com",
      "failMsg": "string",
      "id": 1,
      "name": "Ava Chen",
      "videoUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiOnly` | boolean | Whether the avatar is available only through the API |
| `avatarStatus` | string | Avatar generation status |
| `avatarUrl` | string | Generated avatar video URL |
| `coverUrl` | string | Avatar cover image URL |
| `failMsg` | string | Failure message when generation fails |
| `id` | number | Custom avatar ID |
| `name` | string | Custom avatar name |
| `videoUrl` | string | Source or preview video URL |

## Native endpoint

Through the native JoggAI API, this operation is `GET /v2/avatars/custom` (base URL `https://api.jogg.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-avatars.md) for the provider-specific parameters and requirements.

