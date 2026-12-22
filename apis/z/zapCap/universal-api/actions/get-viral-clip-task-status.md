# ZapCap: Get Viral Clip Task Status

Retrieves clip task status from ZapCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-viral-clip-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZapCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-viral-clip-task-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-viral-clip-task-status/run', {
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
| `videoId` | string | yes | ZapCap video ID. |
| `id` | string | yes | ZapCap clip task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clips": [
        {
          "theme": "string",
          "url": "https://example.com"
        }
      ],
      "error": "string",
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clips[].theme` | string | Provider-supplied clip theme. |
| `clips[].url` | string | Generated clip download URL. |
| `error` | string | Failure reason when present. |
| `id` | string | ZapCap clip task ID. |
| `status` | string | Current clip task status. |

## Native endpoint

Through the native ZapCap API, this operation is `GET /videos/:videoId/clipTask/:id` (base URL `https://api.zapcap.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-viral-clip-task-status.md) for the provider-specific parameters and requirements.

