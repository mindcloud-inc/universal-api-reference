# Pipedream: Get workflow emits

Retrieves emitted event summaries for a workflow in Pipedream.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-workflows-emits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-workflows-emits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-workflows-emits/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | string | yes | The workflow identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event": {},
      "id": "string",
      "indexedAtMs": 1,
      "metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event` | object |  |
| `id` | string |  |
| `indexedAtMs` | number |  |
| `metadata` | object |  |

## Native endpoint

Through the native Pipedream API, this operation is `GET /workflows/{workflow_id}/event_summaries` (base URL `https://api.pipedream.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflows-emits.md) for the provider-specific parameters and requirements.

