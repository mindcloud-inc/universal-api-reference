# Dremio: Create Maintenance Task

Creates a new maintenance task in a Dremio project.

```
POST https://connect.mindcloud.co/v2/universal/apps/dremio/actions/create-maintenance-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dremio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dremio/actions/create-maintenance-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "task": {},
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dremio/actions/create-maintenance-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "task": {},
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes |  |
| `task` | object | yes |  |
| `type` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {},
      "id": "string",
      "isEnabled": true,
      "level": "string",
      "sourceName": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config` | object |  |
| `id` | string |  |
| `isEnabled` | boolean |  |
| `level` | string |  |
| `sourceName` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Dremio API, this operation is `POST /projects/:project_id/maintenance/tasks` (base URL `https://api.dremio.cloud/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-maintenance-task.md) for the provider-specific parameters and requirements.

