# ApproveThis: Get Workflow

Retrieves a workflow from ApproveThis by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/approveThis/actions/get-workflow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ApproveThis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/approveThis/actions/get-workflow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflow": "a19b71e5-d0c2-459d-b34a-612a9f8438d1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/approveThis/actions/get-workflow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflow": "a19b71e5-d0c2-459d-b34a-612a9f8438d1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflow` | string | yes | The workflow ID. Example: `a19b71e5-d0c2-459d-b34a-612a9f8438d1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedAt": "string",
      "id": "string",
      "name": "Ava Chen",
      "status": "string",
      "templateId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedAt` | string |  |
| `id` | string |  |
| `name` | string |  |
| `status` | string |  |
| `templateId` | number |  |

## Native endpoint

Through the native ApproveThis API, this operation is `GET /workflows/:workflow` (base URL `https://app.approvethis.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow.md) for the provider-specific parameters and requirements.

