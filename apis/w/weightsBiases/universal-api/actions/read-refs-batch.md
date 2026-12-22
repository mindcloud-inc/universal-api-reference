# Weights & Biases: Read Refs Batch

Retrieves refs in batch from Weights & Biases.

```
POST https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/read-refs-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weights & Biases `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/read-refs-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "refs": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/read-refs-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "refs": "string"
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
| `refs` | list<string> | yes | W&B refs to resolve in a batch. Accepts multiple values as an array. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Weights & Biases API returns.

## Native endpoint

Through the native Weights & Biases API, this operation is `POST /refs/read_batch` (base URL `https://trace.wandb.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-refs-batch.md) for the provider-specific parameters and requirements.

