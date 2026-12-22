# IN-D KYC India: Check Video Liveness

Retrieves video liveness results from IN-D KYC India.

```
POST https://connect.mindcloud.co/v2/universal/apps/iNDKYCIndia/actions/check-video-liveness/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IN-D KYC India `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iNDKYCIndia/actions/check-video-liveness/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "hello",
    "video": "YmFzZTY0IHZpZGVv",
    "language": "en"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iNDKYCIndia/actions/check-video-liveness/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "hello",
      "video": "YmFzZTY0IHZpZGVv",
      "language": "en"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `term` | string | yes | Term or phrase expected in the video liveness check. Default: `hello`. |
| `video` | string | yes | Base64-encoded video content. Default: `YmFzZTY0IHZpZGVv`. |
| `language` | string | yes | Language code for the liveness term. Default: `en`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | object | Video liveness result message. |

## Native endpoint

Through the native IN-D KYC India API, this operation is `POST /api/liveliness/` (base URL `https://api.kyc.in-d.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-video-liveness.md) for the provider-specific parameters and requirements.

