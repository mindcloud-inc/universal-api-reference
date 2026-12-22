# ChipBot: Get Video



```
POST https://connect.mindcloud.co/v2/universal/apps/chipBot/actions/get-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChipBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chipBot/actions/get-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoExpId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chipBot/actions/get-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoExpId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoExpId` | string | yes | The video experience identifier, for example videxp_xxx. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "buttons": [
        {}
      ],
      "domainId": "string",
      "id": "string",
      "state": "string",
      "type": "string",
      "videoDurationSeconds": 1,
      "videoLocalSrc": "string",
      "videoPosterSrc": "string",
      "videoSrc": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Owning account identifier. |
| `buttons` | array<object> | Configured action buttons. |
| `domainId` | string | Owning domain identifier. |
| `id` | string | Video experience identifier. |
| `state` | string | Video experience state. |
| `type` | string | Video experience type. |
| `videoDurationSeconds` | number | Video duration in seconds. |
| `videoLocalSrc` | string | Local video source path. |
| `videoPosterSrc` | string | Poster image path. |
| `videoSrc` | string | Primary video source path. |

## Native endpoint

Through the native ChipBot API, this operation is `GET /api/v2/connect/accounts/:accountId/domains/:domainId/video-exp/:videoExpId` (base URL `https://getchipbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video.md) for the provider-specific parameters and requirements.

