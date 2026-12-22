# Toolhouse: Delete Schedule



```
POST https://connect.mindcloud.co/v2/universal/apps/toolhouse/actions/delete-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toolhouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toolhouse/actions/delete-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scheduleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toolhouse/actions/delete-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scheduleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scheduleId` | string | yes | The Toolhouse schedule ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "bundle": "string",
      "cadence": "string",
      "callback_url": "https://example.com",
      "chat_archived": true,
      "chat_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "last_ran_at": "2026-05-07T12:00:00.000Z",
      "title": "string",
      "toolhouse_id": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "vars": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `bundle` | string |  |
| `cadence` | string |  |
| `callback_url` | string |  |
| `chat_archived` | boolean |  |
| `chat_id` | string |  |
| `created_at` | date |  |
| `id` | string |  |
| `last_ran_at` | date |  |
| `title` | string |  |
| `toolhouse_id` | string |  |
| `updated_at` | date |  |
| `vars` | object |  |

## Native endpoint

Through the native Toolhouse API, this operation is `DELETE /schedules/:schedule_id` (base URL `https://api.toolhouse.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-schedule.md) for the provider-specific parameters and requirements.

