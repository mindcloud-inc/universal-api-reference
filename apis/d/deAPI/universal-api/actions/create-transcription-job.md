# deAPI: Create Video Transcription Job



```
POST https://connect.mindcloud.co/v2/universal/apps/deAPI/actions/create-transcription-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a deAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deAPI/actions/create-transcription-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deAPI/actions/create-transcription-job/run', {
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
| `includeTs` | string | no | Whether the transcription should include timestamps. |
| `model` | string | no | Transcription model slug from List Models. |
| `returnResultInResponse` | string | no | Return transcription text inline when supported. |
| `sourceUrl` | string | no | Audio or video URL to transcribe. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native deAPI API returns.

## Native endpoint

Through the native deAPI API, this operation is `POST /api/v1/client/transcribe` (base URL `https://api.deapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-transcription-job.md) for the provider-specific parameters and requirements.

