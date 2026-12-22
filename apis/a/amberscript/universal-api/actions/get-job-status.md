# Amberscript: Get Job Status

Retrieves the status of an Amberscript job.

```
POST https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/get-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amberscript `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/get-job-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/get-job-status/run', {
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
| `jobId` | string | yes | The job to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobStatus": {
        "created": "2026-05-07T12:00:00.000Z",
        "filename": "Ava Chen",
        "jobId": "string",
        "jobOptions": {
          "anonymization": "string",
          "burnInSubtitles": true,
          "dresingPehl": true,
          "extendedDelivery": "string",
          "portal": true,
          "timestampEnabledInExport": true
        },
        "jobType": "string",
        "language": "string",
        "nrAudioSeconds": 1,
        "status": "string",
        "transcriptionType": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobStatus.created` | date |  |
| `jobStatus.filename` | string |  |
| `jobStatus.jobId` | string |  |
| `jobStatus.jobOptions.anonymization` | string |  |
| `jobStatus.jobOptions.burnInSubtitles` | boolean |  |
| `jobStatus.jobOptions.dresingPehl` | boolean |  |
| `jobStatus.jobOptions.extendedDelivery` | string |  |
| `jobStatus.jobOptions.portal` | boolean |  |
| `jobStatus.jobOptions.timestampEnabledInExport` | boolean |  |
| `jobStatus.jobType` | string |  |
| `jobStatus.language` | string |  |
| `jobStatus.nrAudioSeconds` | number |  |
| `jobStatus.status` | string |  |
| `jobStatus.transcriptionType` | string |  |

## Native endpoint

Through the native Amberscript API, this operation is `GET /jobs/status` (base URL `https://api.amberscript.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-status.md) for the provider-specific parameters and requirements.

