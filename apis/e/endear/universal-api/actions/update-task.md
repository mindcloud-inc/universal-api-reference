# Endear: Update Task



```
POST https://connect.mindcloud.co/v2/universal/apps/endear/actions/update-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Endear `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/endear/actions/update-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.id": "string",
    "variables.editorId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/endear/actions/update-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.id": "string",
      "variables.editorId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.id` | string | yes | Id for the Endear GraphQL operation. |
| `variables.editorId` | string | yes | Editor Id for the Endear GraphQL operation. |
| `variables.title` | string | no | Title for the Endear GraphQL operation. |
| `variables.description` | string | no | Description for the Endear GraphQL operation. |
| `variables.tags[]` | array<string> | no | Tags for the Endear GraphQL operation. |
| `variables.timeZone` | string | no | Time Zone for the Endear GraphQL operation. |
| `variables.assigneeIds[]` | array<string> | no | Assignee Ids for the Endear GraphQL operation. |
| `variables.notifyAssignees` | boolean | no | Notify Assignees for the Endear GraphQL operation. |
| `variables.completed` | boolean | no | Completed for the Endear GraphQL operation. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.deadline` | object | no | Deadline for the Endear GraphQL operation. |
| `variables.repeat` | object | no | Repeat for the Endear GraphQL operation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |

## Native endpoint

Through the native Endear API, this operation is `POST /graphql` (base URL `https://api.endearhq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-task.md) for the provider-specific parameters and requirements.

