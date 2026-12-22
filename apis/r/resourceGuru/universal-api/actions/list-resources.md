# Resource Guru: List Resources

Retrieves resources from Resource Guru.

```
POST https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/list-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resource Guru `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/list-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/list-resources/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "booking_approver_ids": [
        1
      ],
      "color": "string",
      "created_at": "string",
      "creator_id": 1,
      "first_name": "Ava",
      "historical_timezones": [
        {}
      ],
      "id": 1,
      "last_name": "Chen",
      "last_updated_by": "string",
      "name": "Ava Chen",
      "rate_id": 1,
      "resource_type": {},
      "should_submit_timesheets_from": "string",
      "timesheet_approver_ids": [
        1
      ],
      "timezone": {},
      "type": "string",
      "updated_at": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `booking_approver_ids` | array<number> |  |
| `color` | string |  |
| `created_at` | string |  |
| `creator_id` | number |  |
| `first_name` | string |  |
| `historical_timezones` | array<object> |  |
| `id` | number |  |
| `last_name` | string |  |
| `last_updated_by` | string |  |
| `name` | string |  |
| `rate_id` | number |  |
| `resource_type` | object |  |
| `should_submit_timesheets_from` | string |  |
| `timesheet_approver_ids` | array<number> |  |
| `timezone` | object |  |
| `type` | string |  |
| `updated_at` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Resource Guru API, this operation is `GET /resources` (base URL `https://api.resourceguruapp.com/v1/{{credentials.accountId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-resources.md) for the provider-specific parameters and requirements.

