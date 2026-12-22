# Port API AI: Get Action Run Logs

Retrieves action run logs from Port.

```
POST https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/get-action-run-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Port API AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/get-action-run-logs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/get-action-run-logs/run', {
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
| `runId` | string | yes | The Port action run identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ok": true,
      "runLogs": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ok` | boolean |  |
| `runLogs` | array<object> |  |

## Native endpoint

Through the native Port API AI API, this operation is `GET /actions/runs/:run_id/logs` (base URL `https://api.port.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-action-run-logs.md) for the provider-specific parameters and requirements.

