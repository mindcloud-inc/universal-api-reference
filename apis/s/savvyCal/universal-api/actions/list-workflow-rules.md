# SavvyCal: List Workflow Rules



```
POST https://connect.mindcloud.co/v2/universal/apps/savvyCal/actions/list-workflow-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SavvyCal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/savvyCal/actions/list-workflow-rules/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/savvyCal/actions/list-workflow-rules/run', {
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
| `workflowId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "properties": {
            "recipient": "string",
            "template": "string"
          },
          "type": "string"
        }
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "triggerOffsetAmount": 1,
      "triggerOffsetDirection": "string",
      "triggerOffsetUnit": "string",
      "triggerType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions[].createdAt` | date | When the workflow action was created. |
| `actions[].id` | string | Workflow action identifier. |
| `actions[].properties.recipient` | string | Workflow action recipient. |
| `actions[].properties.template` | string | Workflow action template. |
| `actions[].type` | string | Workflow action type. |
| `createdAt` | date | When the workflow rule was created. |
| `id` | string | Unique workflow rule identifier. |
| `triggerOffsetAmount` | number | Trigger offset amount. |
| `triggerOffsetDirection` | string | Trigger offset direction. |
| `triggerOffsetUnit` | string | Trigger offset unit. |
| `triggerType` | string | Rule trigger type. |

## Native endpoint

Through the native SavvyCal API, this operation is `GET /v1/workflows/:workflow_id/rules` (base URL `https://api.savvycal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflow-rules.md) for the provider-specific parameters and requirements.

