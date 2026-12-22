# ZapCap: Get Caption Task Status

Retrieves caption task status from ZapCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-caption-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZapCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-caption-task-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-caption-task-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoId` | string | yes | ZapCap video ID that owns the task. |
| `id` | string | yes | Caption task ID to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brolls": {},
      "downloadUrl": "https://example.com",
      "id": "string",
      "status": "string",
      "storageIds": {
        "original": "string",
        "render": "string",
        "transcript": "string"
      },
      "transcript": "string",
      "transcriptApproved": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brolls` | object |  |
| `downloadUrl` | string |  |
| `id` | string |  |
| `status` | string |  |
| `storageIds.original` | string |  |
| `storageIds.render` | string |  |
| `storageIds.transcript` | string |  |
| `transcript` | string |  |
| `transcriptApproved` | boolean |  |

## Native endpoint

Through the native ZapCap API, this operation is `GET /videos/:videoId/task/:id` (base URL `https://api.zapcap.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-caption-task-status.md) for the provider-specific parameters and requirements.

