# Layer4: Get Record Request

Retrieves a record request from a Layer4 bucket.

```
POST https://connect.mindcloud.co/v2/universal/apps/layer4/actions/get-record-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Layer4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/get-record-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketId": "string",
    "recordRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/layer4/actions/get-record-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucketId": "string",
      "recordRequestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bucketId` | string | yes | Layer4 bucket ID. |
| `decrypt` | boolean | no | Whether to decrypt the record request. |
| `recordRequestId` | string | yes | Layer4 record request ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucketId": "string",
      "createdAt": "string",
      "files": [
        {}
      ],
      "id": "string",
      "payload": {},
      "recordId": "string",
      "status": "string",
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucketId` | string |  |
| `createdAt` | string |  |
| `files` | array<object> |  |
| `id` | string |  |
| `payload` | object |  |
| `recordId` | string |  |
| `status` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Layer4 API, this operation is `GET /api/v1/buckets/:bucketId/record-requests/:recordRequestId` (base URL `https://www.layer4.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-record-request.md) for the provider-specific parameters and requirements.

