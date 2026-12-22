# ZapCap: Create Caption Task

Creates a caption task in ZapCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/create-caption-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZapCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/create-caption-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": "string",
    "templateId": "string",
    "autoApprove": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/create-caption-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": "string",
      "templateId": "string",
      "autoApprove": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoId` | string | yes | ZapCap video ID to process. |
| `templateId` | string | yes | Caption template ID from List Templates. |
| `autoApprove` | boolean | yes | Whether to skip manual transcript approval. |
| `language` | string | no | Language code for transcription. Default: `en`. Example: `en`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "taskId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `taskId` | string |  |

## Native endpoint

Through the native ZapCap API, this operation is `POST /videos/:videoId/task` (base URL `https://api.zapcap.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-caption-task.md) for the provider-specific parameters and requirements.

