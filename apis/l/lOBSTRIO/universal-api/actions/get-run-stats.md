# LOBSTR.IO: Get Run Stats

Retrieves run stats from LOBSTR.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-run-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LOBSTR.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-run-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "runHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-run-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "runHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `runHash` | string | yes | The unique identifier (hash) of the run. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentTask": "string",
      "duration": "string",
      "endedAt": "string",
      "eta": "string",
      "id": "string",
      "isDone": true,
      "object": "string",
      "percentDone": "string",
      "resultsDone": 1,
      "resultsTotal": 1,
      "startedAt": "string",
      "totalResults": 1,
      "totalTasks": 1,
      "totalTasksDone": 1,
      "totalTasksLeft": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentTask` | string |  |
| `duration` | string |  |
| `endedAt` | string |  |
| `eta` | string |  |
| `id` | string |  |
| `isDone` | boolean |  |
| `object` | string |  |
| `percentDone` | string |  |
| `resultsDone` | number |  |
| `resultsTotal` | number |  |
| `startedAt` | string |  |
| `totalResults` | number |  |
| `totalTasks` | number |  |
| `totalTasksDone` | number |  |
| `totalTasksLeft` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native LOBSTR.IO API, this operation is `GET /v1/runs/:run_hash/stats` (base URL `https://api.lobstr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-run-stats.md) for the provider-specific parameters and requirements.

