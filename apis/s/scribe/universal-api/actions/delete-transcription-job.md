# 3Scribe: Delete Transcription Job

Deletes an existing transcription job from 3Scribe.

```
POST https://connect.mindcloud.co/v2/universal/apps/scribe/actions/delete-transcription-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 3Scribe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scribe/actions/delete-transcription-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scribe/actions/delete-transcription-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The unique identifying code for the transcription job. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native 3Scribe API returns.

## Native endpoint

Through the native 3Scribe API, this operation is `DELETE /jobs/:jobid` (base URL `https://api.3scri.be`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-transcription-job.md) for the provider-specific parameters and requirements.

