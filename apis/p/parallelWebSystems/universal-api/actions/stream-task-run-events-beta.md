# Parallel Web Systems: Stream Task Run Events Beta



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/stream-task-run-events-beta/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/stream-task-run-events-beta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "runId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/stream-task-run-events-beta/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "runId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `runId` | string | yes | The Parallel task run ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event_id": "string",
      "message": "string",
      "progress_meter": 1,
      "source_stats": {
        "num_sources_considered": 1,
        "num_sources_read": 1
      },
      "timestamp": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event_id` | string | Event identifier. |
| `message` | string | Progress message. |
| `progress_meter` | number | Progress percentage or fractional progress. |
| `source_stats.num_sources_considered` | number | Number of sources considered. |
| `source_stats.num_sources_read` | number | Number of sources read. |
| `timestamp` | date | Event timestamp. |
| `type` | string | Event type. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `GET /v1beta/tasks/runs/:run_id/events` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/stream-task-run-events-beta.md) for the provider-specific parameters and requirements.

