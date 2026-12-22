# MessageBird: Get Allow/Block Bulk Upload Status



```
POST https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/get-allowblock-bulk-upload-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MessageBird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/get-allowblock-bulk-upload-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "bulkId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/get-allowblock-bulk-upload-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "bulkId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The Bird workspace ID that owns the bulk upload. |
| `bulkId` | string | yes | The Bird bulk upload ID to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bulkId": "string",
      "currentIndex": 1,
      "errors": [
        "string"
      ],
      "status": "string",
      "total": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bulkId` | string |  |
| `currentIndex` | number |  |
| `errors` | array<string> |  |
| `status` | string |  |
| `total` | number |  |
| `updatedAt` | date |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native MessageBird API, this operation is `GET /workspaces/:workspaceId/conversation-allowblock-rules-bulk/:bulkId/status` (base URL `https://api.bird.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-allowblock-bulk-upload-status.md) for the provider-specific parameters and requirements.

