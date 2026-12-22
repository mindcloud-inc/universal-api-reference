# Langfuse: List Scores

Retrieves scores from Langfuse.

```
POST https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-scores/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langfuse `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-scores/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-scores/run', {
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
| `configId` | string | no |  |
| `datasetRunId` | string | no |  |
| `dataType` | string | no |  |
| `environment` | string | no |  |
| `fields` | string | no |  |
| `filter` | string | no |  |
| `fromTimestamp` | string | no |  |
| `name` | string | no |  |
| `observationId` | string | no |  |
| `operator` | string | no |  |
| `queueId` | string | no |  |
| `scoreIds` | string | no |  |
| `sessionId` | string | no |  |
| `source` | string | no |  |
| `toTimestamp` | string | no |  |
| `traceId` | string | no |  |
| `traceTags` | string | no |  |
| `userId` | string | no |  |
| `value` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorUserId": "string",
      "comment": "string",
      "configId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "datasetRunId": "string",
      "dataType": "string",
      "environment": "string",
      "id": "string",
      "metadata": "string",
      "name": "Ava Chen",
      "observationId": "string",
      "queueId": "string",
      "sessionId": "string",
      "source": "string",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "traceId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorUserId` | string |  |
| `comment` | string |  |
| `configId` | string |  |
| `createdAt` | date |  |
| `datasetRunId` | string |  |
| `dataType` | string |  |
| `environment` | string |  |
| `id` | string |  |
| `metadata` | string |  |
| `name` | string |  |
| `observationId` | string |  |
| `queueId` | string |  |
| `sessionId` | string |  |
| `source` | string |  |
| `timestamp` | date |  |
| `traceId` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Langfuse API, this operation is `GET /v2/scores` (base URL `https://cloud.langfuse.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-scores.md) for the provider-specific parameters and requirements.

