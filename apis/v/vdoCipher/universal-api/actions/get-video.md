# VdoCipher: Get Video

Retrieves video details from VdoCipher.

```
POST https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/get-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VdoCipher `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/get-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/get-video/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "length": 1,
      "mobileReso": [
        1
      ],
      "public": true,
      "reso": [
        1
      ],
      "status": "string",
      "thumbUrl": "https://example.com",
      "title": "string",
      "upload_time": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | string |  |
| `length` | number |  |
| `mobileReso` | array<number> |  |
| `public` | boolean |  |
| `reso` | array<number> |  |
| `status` | string |  |
| `thumbUrl` | string |  |
| `title` | string |  |
| `upload_time` | number |  |

## Native endpoint

Through the native VdoCipher API, this operation is `GET /videos/:videoId` (base URL `https://dev.vdocipher.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video.md) for the provider-specific parameters and requirements.

