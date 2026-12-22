# Cryotos: List Template Histories By Workflow ID



```
POST https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-template-histories-by-workflow-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryotos `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-template-histories-by-workflow-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/list-template-histories-by-workflow-id/run', {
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
| `workflowId` | string | yes | The workflow ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "creationDate": "string",
      "id": 1,
      "reportQuerySchema": "string",
      "templateId": 1,
      "templateName": "Ava Chen",
      "templateSchema": "string",
      "templateVersion": 1,
      "templateWorkflowId": 1,
      "templateWorkflowName": "Ava Chen",
      "updationDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `creationDate` | string |  |
| `id` | number |  |
| `reportQuerySchema` | string |  |
| `templateId` | number |  |
| `templateName` | string |  |
| `templateSchema` | string |  |
| `templateVersion` | number |  |
| `templateWorkflowId` | number |  |
| `templateWorkflowName` | string |  |
| `updationDate` | string |  |

## Native endpoint

Through the native Cryotos API, this operation is `GET /api/template-histories/findByWorkflowId/:workflowId` (base URL `https://app.cryotos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-template-histories-by-workflow-id.md) for the provider-specific parameters and requirements.

