# GoCanvas: Retrieve Workflow



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-workflow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-workflow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/retrieve-workflow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | number | yes | Identifier of the workflow. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedNotificationReceiver": "string",
      "completedNotificationType": "string",
      "formId": 1,
      "id": 1,
      "initalStateName": "Ava Chen",
      "submissionOwnerFlag": "string",
      "type": "string",
      "versionNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedNotificationReceiver` | string |  |
| `completedNotificationType` | string |  |
| `formId` | number |  |
| `id` | number |  |
| `initalStateName` | string |  |
| `submissionOwnerFlag` | string |  |
| `type` | string |  |
| `versionNumber` | number |  |

## Native endpoint

Through the native GoCanvas API, this operation is `GET /workflows/:workflowId` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-workflow.md) for the provider-specific parameters and requirements.

