# Google Dialogflow: Export Flow

Exports a flow from Google Dialogflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/export-flow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Dialogflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/export-flow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "projects/my-project/locations/global/agents/agent-id/flows/flow-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/export-flow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "projects/my-project/locations/global/agents/agent-id/flows/flow-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Required Dialogflow flow resource name. Example: `projects/my-project/locations/global/agents/agent-id/flows/flow-id`. |
| `body` | object | no | ExportFlowRequest JSON body. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "done": true,
      "error": {},
      "metadata": {},
      "name": "Ava Chen",
      "response": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `done` | boolean |  |
| `error` | object |  |
| `metadata` | object |  |
| `name` | string |  |
| `response` | object |  |

## Native endpoint

Through the native Google Dialogflow API, this operation is `POST v3/:name:export` (base URL `https://dialogflow.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-flow.md) for the provider-specific parameters and requirements.

