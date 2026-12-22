# Extruct AI: Get Discovery Task Results

Retrieves discovery task results from Extruct AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/get-discovery-task-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extruct AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/get-discovery-task-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task_id": "00000000-0000-0000-0000-000000000000"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/get-discovery-task-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task_id": "00000000-0000-0000-0000-000000000000"
    },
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
| `task_id` | string | yes | Deep Search task identifier. Example: `00000000-0000-0000-0000-000000000000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoDataSources": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "criteria": [
        {}
      ],
      "dataSources": [
        "string"
      ],
      "desiredNumResults": 1,
      "id": "string",
      "isExhausted": true,
      "numResults": 1,
      "numResultsDiscovered": 1,
      "numResultsEnriched": 1,
      "numResultsEvaluated": 1,
      "query": "string",
      "results": [
        {}
      ],
      "status": "string",
      "tableId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoDataSources` | boolean |  |
| `createdAt` | date |  |
| `criteria` | array<object> |  |
| `dataSources` | array<string> |  |
| `desiredNumResults` | number |  |
| `id` | string |  |
| `isExhausted` | boolean |  |
| `numResults` | number |  |
| `numResultsDiscovered` | number |  |
| `numResultsEnriched` | number |  |
| `numResultsEvaluated` | number |  |
| `query` | string |  |
| `results` | array<object> |  |
| `status` | string |  |
| `tableId` | string |  |

## Native endpoint

Through the native Extruct AI API, this operation is `GET /v1/discovery_tasks/:task_id/results` (base URL `https://api.extruct.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-discovery-task-results.md) for the provider-specific parameters and requirements.

