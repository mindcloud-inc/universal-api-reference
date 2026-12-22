# Scoro: View Task

Retrieves task details from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Scoro task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activity_id": 1,
      "activity_type": "string",
      "assigned_to": 1,
      "datetime_due": "string",
      "duration_actual": "string",
      "duration_planned": "string",
      "event_id": 1,
      "event_name": "Ava Chen",
      "is_completed": 1,
      "project_id": 1,
      "project_name": "Ava Chen",
      "start_datetime": "string",
      "status": "string",
      "status_name": "Ava Chen",
      "time_entries": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activity_id` | number |  |
| `activity_type` | string |  |
| `assigned_to` | number |  |
| `datetime_due` | string |  |
| `duration_actual` | string |  |
| `duration_planned` | string |  |
| `event_id` | number |  |
| `event_name` | string |  |
| `is_completed` | number |  |
| `project_id` | number |  |
| `project_name` | string |  |
| `start_datetime` | string |  |
| `status` | string |  |
| `status_name` | string |  |
| `time_entries` | array<object> |  |

## Native endpoint

Through the native Scoro API, this operation is `POST tasks/view/:id` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-task.md) for the provider-specific parameters and requirements.

