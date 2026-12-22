# Parallel Web Systems: Retrieve Task Run Input



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-task-run-input/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-task-run-input/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-task-run-input/run', {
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
      "input": "string",
      "previous_interaction_id": "string",
      "processor": "string",
      "source_policy": {
        "after_date": "2026-05-07T12:00:00.000Z",
        "exclude_domains": "string",
        "include_domains": "string"
      },
      "task_spec": {
        "output_schema": {
          "type": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `input` | string | Task input payload. |
| `previous_interaction_id` | string | Previous interaction identifier. |
| `processor` | string | Processor used for the task run. |
| `source_policy.after_date` | date | Earliest source date. |
| `source_policy.exclude_domains` | string | Excluded domains filter. |
| `source_policy.include_domains` | string | Included domains filter. |
| `task_spec.output_schema.type` | string | Output schema type. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `GET /v1/tasks/runs/:run_id/input` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-task-run-input.md) for the provider-specific parameters and requirements.

