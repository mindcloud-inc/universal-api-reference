# ClickUp: Remove Custom Field Value

Remove data from a Custom field on a task.

```
POST https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/remove-custom-field-value/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/remove-custom-field-value/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string",
    "fieldId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/remove-custom-field-value/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string",
      "fieldId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes |  |
| `fieldId` | string | yes |  |
| `customTaskids` | boolean | no | If you want to reference a task by its Custom Task ID, this value must be true. |
| `teamId` | number | no | When the custom_task_ids parameter is set to true, the Workspace ID must be provided using the team_id parameter. For example: custom_task_ids=true&team_id=123. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Empty object response on success. |

## Native endpoint

Through the native ClickUp API, this operation is `DELETE task/:task_id/field/:field_id` (base URL `https://api.clickup.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-custom-field-value.md) for the provider-specific parameters and requirements.

