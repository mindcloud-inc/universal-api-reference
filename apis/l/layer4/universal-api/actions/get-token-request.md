# Layer4: Get Token Request

Retrieves a token request from a Layer4 bucket.

```
POST https://connect.mindcloud.co/v2/universal/apps/layer4/actions/get-token-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Layer4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/get-token-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketId": "string",
    "tokenRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/layer4/actions/get-token-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucketId": "string",
      "tokenRequestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bucketId` | string | yes | The Layer4 bucket identifier. |
| `tokenRequestId` | string | yes | The Layer4 token request identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucketId": "string",
      "files": [
        {}
      ],
      "id": "string",
      "image": {},
      "payload": {},
      "status": "string",
      "tokenId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucketId` | string |  |
| `files` | array<object> |  |
| `id` | string |  |
| `image` | object |  |
| `payload` | object |  |
| `status` | string |  |
| `tokenId` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Layer4 API, this operation is `GET /api/v1/buckets/:bucketId/token-requests/:tokenRequestId` (base URL `https://www.layer4.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-token-request.md) for the provider-specific parameters and requirements.

