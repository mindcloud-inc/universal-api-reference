# HoneyHive: Get Run

Retrieves an evaluation run from HoneyHive.

```
POST https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-run/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoneyHive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-run/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-run/run', {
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
| `runId` | string | yes | Run ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "evaluation": {
        "configuration": {},
        "createdAt": "string",
        "datapointIds": [
          "string"
        ],
        "datasetId": "string",
        "eventIds": [
          "string"
        ],
        "metadata": {},
        "name": "Ava Chen",
        "project": "string",
        "results": {},
        "runId": "string",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `evaluation` | object |  |
| `evaluation.configuration` | object |  |
| `evaluation.createdAt` | string |  |
| `evaluation.datapointIds` | array<string> |  |
| `evaluation.datasetId` | string |  |
| `evaluation.eventIds` | array<string> |  |
| `evaluation.metadata` | object |  |
| `evaluation.name` | string |  |
| `evaluation.project` | string |  |
| `evaluation.results` | object |  |
| `evaluation.runId` | string |  |
| `evaluation.status` | string |  |

## Native endpoint

Through the native HoneyHive API, this operation is `GET /runs/{run_id}` (base URL `https://api.honeyhive.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-run.md) for the provider-specific parameters and requirements.

