# Amberscript: List Jobs

Retrieves jobs from your Amberscript account.

```
POST https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/list-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amberscript `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/list-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/list-jobs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `jobId` | string | no | Return only the job with this ID. |
| `jobType` | string | no | Filter jobs by type, such as `perfect` or `direct`. |
| `status` | string | no | Filter jobs by status: `OPEN`, `ERROR`, or `DONE`. |
| `transcriptionType` | string | no | Filter jobs by transcription type, such as `transcription`. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `filename` | string |  |
| `jobId` | string |  |
| `jobOptions.anonymization` | string |  |
| `jobOptions.burnInSubtitles` | boolean |  |
| `jobOptions.dresingPehl` | boolean |  |
| `jobOptions.extendedDelivery` | string |  |
| `jobOptions.portal` | boolean |  |
| `jobOptions.timestampEnabledInExport` | boolean |  |
| `jobType` | string |  |
| `language` | string |  |
| `nrAudioSeconds` | number |  |
| `status` | string |  |
| `transcriptionType` | string |  |

## Native endpoint

Through the native Amberscript API, this operation is `GET /jobs` (base URL `https://api.amberscript.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-jobs.md) for the provider-specific parameters and requirements.

