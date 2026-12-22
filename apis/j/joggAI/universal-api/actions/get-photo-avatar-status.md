# JoggAI: Get Photo Avatar Status



```
POST https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/get-photo-avatar-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JoggAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/get-photo-avatar-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "photoId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/get-photo-avatar-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "photoId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `photoId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "imageKeyList": [
        [
          "string"
        ]
      ],
      "imageUrlList": [
        [
          "https://example.com"
        ]
      ],
      "msg": "string",
      "photoId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `imageKeyList[]` | array<string> | Generated image keys |
| `imageUrlList[]` | array<string> | Generated image URLs |
| `msg` | string | Provider status message |
| `photoId` | string | Photo avatar request ID |
| `status` | string | Generation status |

## Native endpoint

Through the native JoggAI API, this operation is `GET /v2/photo_avatar/photo` (base URL `https://api.jogg.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-photo-avatar-status.md) for the provider-specific parameters and requirements.

