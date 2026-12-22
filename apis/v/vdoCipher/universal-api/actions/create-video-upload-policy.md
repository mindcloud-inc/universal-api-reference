# VdoCipher: Create Video Upload Policy

Retrieves an upload policy for a new VdoCipher video.

```
POST https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/create-video-upload-policy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VdoCipher `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/create-video-upload-policy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/create-video-upload-policy/run', {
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
| `title` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "key": "string",
      "policy": "string",
      "uploadLink": "https://example.com",
      "videoId": "string",
      "x-amz-algorithm": "string",
      "x-amz-credentials": "string",
      "x-amz-date": "string",
      "x-amz-signature": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key` | string |  |
| `policy` | string |  |
| `uploadLink` | string |  |
| `videoId` | string |  |
| `x-amz-algorithm` | string |  |
| `x-amz-credentials` | string |  |
| `x-amz-date` | string |  |
| `x-amz-signature` | string |  |

## Native endpoint

Through the native VdoCipher API, this operation is `PUT /videos` (base URL `https://dev.vdocipher.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-video-upload-policy.md) for the provider-specific parameters and requirements.

