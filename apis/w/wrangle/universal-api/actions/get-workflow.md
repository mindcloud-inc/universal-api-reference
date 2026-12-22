# Wrangle: Get Workflow



```
POST https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-workflow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wrangle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-workflow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowId": "workflow_uuid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-workflow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowId": "workflow_uuid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | string | yes | The Wrangle workflow ID. Example: `workflow_uuid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "workflow": {
        "id": "string",
        "intakeFormFields": [
          {
            "fieldId": "string",
            "fieldLabel": "string",
            "fieldType": "string",
            "isRequired": true
          }
        ],
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |
| `workflow.id` | string |  |
| `workflow.intakeFormFields[].fieldId` | string |  |
| `workflow.intakeFormFields[].fieldLabel` | string |  |
| `workflow.intakeFormFields[].fieldType` | string |  |
| `workflow.intakeFormFields[].isRequired` | boolean |  |
| `workflow.name` | string |  |

## Native endpoint

Through the native Wrangle API, this operation is `GET /workflows/:workflowId` (base URL `https://slack.wrangle.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow.md) for the provider-specific parameters and requirements.

