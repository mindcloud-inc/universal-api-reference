# Digiclose: List Pipeline Deal Phases



```
POST https://connect.mindcloud.co/v2/universal/apps/digiclose/actions/list-pipeline-deal-phases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digiclose `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiclose/actions/list-pipeline-deal-phases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pipelineId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiclose/actions/list-pipeline-deal-phases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pipelineId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pipelineId` | number | yes | Unique identifier for the pipeline. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "colorRgb": "string",
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `colorRgb` | string |  |
| `id` | number |  |
| `name` | string |  |

## Native endpoint

Through the native Digiclose API, this operation is `GET /pipelines/:pipeline_id/deal-phases` (base URL `https://app.digiclose.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pipeline-deal-phases.md) for the provider-specific parameters and requirements.

