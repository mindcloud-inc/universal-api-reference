# Enrich.so: Poll Reveal Or Enrich Job

Retrieves reveal or enrich job status from Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/poll-reveal-or-enrich-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/poll-reveal-or-enrich-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "665a1f4e2c3b7800129dce04"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/poll-reveal-or-enrich-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "665a1f4e2c3b7800129dce04"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Reveal or enrich job ID. Default: `665a1f4e2c3b7800129dce04`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "jobId": "string",
      "processedItems": 1,
      "progress": 1,
      "status": "string",
      "totalItems": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedAt` | date | Job completion timestamp. |
| `createdAt` | date | Job creation timestamp. |
| `jobId` | string | Reveal or enrich job identifier. |
| `processedItems` | number | Items processed so far. |
| `progress` | number | Completion percentage from 0 to 100. |
| `status` | string | Current job status. |
| `totalItems` | number | Total items in the job. |
| `type` | string | Reveal or enrich job type. |

## Native endpoint

Through the native Enrich.so API, this operation is `GET /lead-finder/reveal-jobs/{jobId}` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/poll-reveal-or-enrich-job.md) for the provider-specific parameters and requirements.

