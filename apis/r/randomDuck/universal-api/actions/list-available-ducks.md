# Random Duck: List Available Ducks



```
POST https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/list-available-ducks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Random Duck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/list-available-ducks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/list-available-ducks/run', {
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
      "gif_count": 1,
      "gifs": [
        "string"
      ],
      "http": [
        "string"
      ],
      "image_count": 1,
      "images": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gif_count` | number | Available GIF filename count. |
| `gifs` | array<string> | Available GIF filenames. |
| `http` | array<string> | Available HTTP-status duck JPEG filenames. |
| `image_count` | number | Available JPEG filename count. |
| `images` | array<string> | Available JPEG filenames. |

## Native endpoint

Through the native Random Duck API, this operation is `GET /list` (base URL `https://random-d.uk/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-ducks.md) for the provider-specific parameters and requirements.

