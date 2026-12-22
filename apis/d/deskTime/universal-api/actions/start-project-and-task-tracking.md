# DeskTime: Start Project and Task Tracking

Starts time tracking for a DeskTime project and task.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/start-project-and-task-tracking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeskTime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/start-project-and-task-tracking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "MindCloud Sandbox"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/start-project-and-task-tracking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "MindCloud Sandbox"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Project name. Example: `MindCloud Sandbox`. |
| `task` | string | no | Task name. Example: `Initial Task`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "__request_time": "string",
      "started": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__request_time` | string |  |
| `started` | boolean |  |

## Native endpoint

Through the native DeskTime API, this operation is `GET /start-project` (base URL `https://desktime.com/api/v2/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-project-and-task-tracking.md) for the provider-specific parameters and requirements.

