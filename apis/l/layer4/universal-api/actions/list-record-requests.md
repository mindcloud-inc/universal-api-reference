# Layer4: List Record Requests

Retrieves record requests from a Layer4 bucket.

```
POST https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-record-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Layer4 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-record-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/layer4/actions/list-record-requests/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucketId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bucketId` | string | yes | The Layer4 bucket identifier. |
| `status[]` | array<string> | no | Filter record requests by one or more statuses. |
| `type[]` | array<string> | no | Filter record requests by one or more request types. |
| `decrypt` | boolean | no | Return decrypted record requests when available. |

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

Through the native Layer4 API, this operation is `GET /api/v1/buckets/:bucketId/record-requests` (base URL `https://www.layer4.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-record-requests.md) for the provider-specific parameters and requirements.

