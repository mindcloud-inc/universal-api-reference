# Speech is Cheap: Get Transcription Job

Retrieves a transcription job from Speech is Cheap.

```
POST https://connect.mindcloud.co/v2/universal/apps/speechIsCheap/actions/get-transcription-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Speech is Cheap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speechIsCheap/actions/get-transcription-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "00000000-1111-7222-b333-444444444444-sic"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/speechIsCheap/actions/get-transcription-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "00000000-1111-7222-b333-444444444444-sic"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Speech is Cheap transcription job ID. Example: `00000000-1111-7222-b333-444444444444-sic`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "output": {
        "error": "string",
        "segments": [
          [
            {}
          ]
        ]
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Speech is Cheap transcription job identifier. |
| `output` | object | Transcription output object. It is empty for pending or canceled jobs. |
| `output.error` | string | Failure message when the job fails. |
| `output.segments[]` | array<object> | Completed transcription segments when JSON output is available. |
| `output.segments[].confidence` | number | Transcription or label confidence when returned. |
| `output.segments[].end` | number | Segment end time in seconds. |
| `output.segments[].id` | number | Segment identifier. |
| `output.segments[].label` | string | Audio label when label-audio is enabled. |
| `output.segments[].language` | string | Detected segment language when returned. |
| `output.segments[].processingDurationInS` | number | Segment processing duration in seconds when returned. |
| `output.segments[].seek` | number | Segment seek offset when returned. |
| `output.segments[].speakerId` | string | Speaker label when speaker parsing is enabled. |
| `output.segments[].start` | number | Segment start time in seconds. |
| `output.segments[].text` | string | Transcribed segment text. |
| `output.segments[].words[]` | array<object> | Word-level timing rows when word parsing is enabled. |
| `output.segments[].words[].end` | number | Word end time in seconds. |
| `output.segments[].words[].start` | number | Word start time in seconds. |
| `output.segments[].words[].text` | string | Recognized word text. |
| `status` | string | Job status, such as PENDING, COMPLETED, CANCELED, or FAILED. |

## Native endpoint

Through the native Speech is Cheap API, this operation is `GET /jobs/:job_id` (base URL `https://api.speechischeap.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transcription-job.md) for the provider-specific parameters and requirements.

