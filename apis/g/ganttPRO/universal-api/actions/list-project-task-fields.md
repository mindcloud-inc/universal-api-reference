# GanttPRO: List Project Task Fields

Retrieves task fields for a specific GanttPRO project.

```
POST https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-task-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GanttPRO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-task-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-task-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project identifier used to return task field definitions for one project. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isCustom": true,
      "key": "string",
      "name": "Ava Chen",
      "options": [
        {}
      ],
      "type": "string",
      "writable": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isCustom` | boolean |  |
| `key` | string |  |
| `name` | string |  |
| `options` | array<object> |  |
| `type` | string |  |
| `writable` | number |  |

## Native endpoint

Through the native GanttPRO API, this operation is `GET /projects/taskFields` (base URL `https://api.ganttpro.com/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-task-fields.md) for the provider-specific parameters and requirements.

