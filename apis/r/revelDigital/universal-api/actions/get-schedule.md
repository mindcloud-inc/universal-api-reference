# Revel Digital: Get Schedule



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the schedule. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conditions": [
        {}
      ],
      "created_by_id": "string",
      "created_on": "string",
      "devices": [
        {}
      ],
      "end_date": "string",
      "end_time": "string",
      "friday": true,
      "group_id": "string",
      "group_name": "Ava Chen",
      "id": "string",
      "modified_by_id": "string",
      "modified_on": "string",
      "monday": true,
      "name": "Ava Chen",
      "playlist_id": "string",
      "priority": "string",
      "saturday": true,
      "start_date": "string",
      "start_time": "string",
      "sunday": true,
      "tags": "string",
      "template_id": "string",
      "thursday": true,
      "tuesday": true,
      "type": "string",
      "wednesday": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conditions` | array<object> |  |
| `created_by_id` | string |  |
| `created_on` | string |  |
| `devices` | array<object> |  |
| `end_date` | string |  |
| `end_time` | string |  |
| `friday` | boolean |  |
| `group_id` | string |  |
| `group_name` | string |  |
| `id` | string |  |
| `modified_by_id` | string |  |
| `modified_on` | string |  |
| `monday` | boolean |  |
| `name` | string |  |
| `playlist_id` | string |  |
| `priority` | string |  |
| `saturday` | boolean |  |
| `start_date` | string |  |
| `start_time` | string |  |
| `sunday` | boolean |  |
| `tags` | string |  |
| `template_id` | string |  |
| `thursday` | boolean |  |
| `tuesday` | boolean |  |
| `type` | string |  |
| `wednesday` | boolean |  |

## Native endpoint

Through the native Revel Digital API, this operation is `GET /schedules/:id` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schedule.md) for the provider-specific parameters and requirements.

