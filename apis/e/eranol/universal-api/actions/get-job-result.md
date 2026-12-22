# Eranol: Get Job Result

Retrieves the result of an Eranol job.

```
POST https://connect.mindcloud.co/v2/universal/apps/eranol/actions/get-job-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eranol `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eranol/actions/get-job-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "job_id": "460719d5-d0ad-4fd8-a81c-ebc2435fbfaa"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eranol/actions/get-job-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "job_id": "460719d5-d0ad-4fd8-a81c-ebc2435fbfaa"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `job_id` | string | yes | Job ID returned by an Eranol create action. Example: `460719d5-d0ad-4fd8-a81c-ebc2435fbfaa`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": 1,
      "filename": "Ava Chen",
      "format": "string",
      "jobId": "string",
      "jobType": "string",
      "resolution": "string",
      "url": "https://example.com",
      "videoCodec": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | number | Result media duration in seconds. |
| `filename` | string | Result file name. |
| `format` | string | Result media format. |
| `jobId` | string | Unique Eranol job identifier. |
| `jobType` | string | Provider job type label. |
| `resolution` | string | Result media resolution. |
| `url` | string | Result file URL. |
| `videoCodec` | string | Result video codec when available. |

## Native endpoint

Through the native Eranol API, this operation is `GET /ffmpeg/result/:job_id` (base URL `https://eranol.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-result.md) for the provider-specific parameters and requirements.

