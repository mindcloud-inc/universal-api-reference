# Scoro: View Calendar Event

Retrieves calendar event details from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-calendar-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-calendar-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-calendar-event/run', {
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
| `id` | string | no | Scoro calendar event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activity_id": 1,
      "activity_type": "string",
      "cal_user": [
        {}
      ],
      "call_link": "https://example.com",
      "company_id": 1,
      "created_date": "string",
      "description": "string",
      "duration_planned": "string",
      "end_datetime": "string",
      "event_id": 1,
      "event_name": "Ava Chen",
      "event_type": "string",
      "guests": [
        {}
      ],
      "modified_date": "string",
      "owner_email": "ava@example.com",
      "owner_id": 1,
      "person_id": 1,
      "project_id": 1,
      "repeat_id": 1,
      "resources": [
        {}
      ],
      "start_datetime": "string",
      "status": "string",
      "status_name": "Ava Chen"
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
| `cal_user` | array<object> |  |
| `call_link` | string |  |
| `company_id` | number |  |
| `created_date` | string |  |
| `description` | string |  |
| `duration_planned` | string |  |
| `end_datetime` | string |  |
| `event_id` | number |  |
| `event_name` | string |  |
| `event_type` | string |  |
| `guests` | array<object> |  |
| `modified_date` | string |  |
| `owner_email` | string |  |
| `owner_id` | number |  |
| `person_id` | number |  |
| `project_id` | number |  |
| `repeat_id` | number |  |
| `resources` | array<object> |  |
| `start_datetime` | string |  |
| `status` | string |  |
| `status_name` | string |  |

## Native endpoint

Through the native Scoro API, this operation is `POST calendar/view/:id` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-calendar-event.md) for the provider-specific parameters and requirements.

