# Enrich.so: List Reveal Or Enrich Jobs

Retrieves reveal or enrich jobs from Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/list-reveal-or-enrich-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/list-reveal-or-enrich-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/list-reveal-or-enrich-jobs/run', {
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
| `status` | string | no | Optional job status filter. |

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
| `status` | string | Current job status. |
| `totalItems` | number | Total items in the job. |
| `type` | string | Reveal or enrich job type. |

## Native endpoint

Through the native Enrich.so API, this operation is `GET /lead-finder/reveal-jobs` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-reveal-or-enrich-jobs.md) for the provider-specific parameters and requirements.

