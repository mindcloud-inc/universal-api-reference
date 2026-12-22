# BrowserAct: Retrieve Workflow

Retrieves a workflow from BrowserAct.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-workflow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrowserAct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-workflow/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-workflow/run', {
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
| `workflowId` | string | yes | Workflow ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createAt": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "publishAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createAt` | string | Workflow creation timestamp. |
| `description` | string | Workflow description. |
| `id` | string | Workflow ID. |
| `name` | string | Workflow name. |
| `publishAt` | string | Workflow publish timestamp. |

## Native endpoint

Through the native BrowserAct API, this operation is `GET /get-workflow` (base URL `https://api.browseract.com/v2/workflow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-workflow.md) for the provider-specific parameters and requirements.

