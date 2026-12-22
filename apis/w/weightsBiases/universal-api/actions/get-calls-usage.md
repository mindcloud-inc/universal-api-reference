# Weights & Biases: Get Calls Usage

Retrieves call usage metrics from Weights & Biases.

```
POST https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-calls-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weights & Biases `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-calls-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-calls-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes | W&B project identifier in entity/project format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "call_usage": {},
      "unfinished_call_ids": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `call_usage` | object | Aggregated usage metrics keyed by root call ID. |
| `unfinished_call_ids` | array<string> | Root call IDs whose aggregation did not finish. |

## Native endpoint

Through the native Weights & Biases API, this operation is `POST /calls/usage` (base URL `https://trace.wandb.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-calls-usage.md) for the provider-specific parameters and requirements.

