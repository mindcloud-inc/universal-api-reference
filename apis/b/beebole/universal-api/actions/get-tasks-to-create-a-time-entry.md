# Beebole: Get Tasks to Create a Time Entry

Retrieves tasks for creating a time entry in Beebole.

```
POST https://connect.mindcloud.co/v2/universal/apps/beebole/actions/get-tasks-to-create-a-time-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beebole `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beebole/actions/get-tasks-to-create-a-time-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subproject.id": "37",
    "date": "2026-03-23"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beebole/actions/get-tasks-to-create-a-time-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subproject.id": "37",
      "date": "2026-03-23"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subproject.id` | number | yes | The Beebole subproject identifier whose available tasks should be listed. Example: `37`. |
| `project.id` | number | no | Optional project identifier used when tasks are configured directly on a project in the connected account. Example: `26`. |
| `date` | string | yes | The date used by Beebole to evaluate which tasks are available. Example: `2026-03-23`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Beebole API returns.

## Native endpoint

Through the native Beebole API, this operation is `POST` (base URL `https://beebole-apps.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tasks-to-create-a-time-entry.md) for the provider-specific parameters and requirements.

