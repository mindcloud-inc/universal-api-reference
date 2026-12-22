# Lome: List Recent Community Responses

Retrieves recent responses for a specific Lome community.

```
POST https://connect.mindcloud.co/v2/universal/apps/lome/actions/list-recent-community-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lome/actions/list-recent-community-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "boardId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lome/actions/list-recent-community-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "boardId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `boardId` | string | yes | The Lome community board ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "community": "string",
      "contact_email": "ava@example.com",
      "contact_name": "Ava Chen",
      "contact_phone": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "event_id": "string",
      "event_link": "https://example.com",
      "event_title": "string",
      "id": "string",
      "response_custom_fields": {},
      "response_date": "2026-05-07T12:00:00.000Z",
      "response_end_time": "2026-05-07T12:00:00.000Z",
      "response_formatted": "string",
      "response_group": "string",
      "response_item": "string",
      "response_message": "string",
      "response_number": 1,
      "response_start_time": "2026-05-07T12:00:00.000Z",
      "type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `community` | string |  |
| `contact_email` | string |  |
| `contact_name` | string |  |
| `contact_phone` | string |  |
| `created_at` | date |  |
| `event_id` | string |  |
| `event_link` | string |  |
| `event_title` | string |  |
| `id` | string |  |
| `response_custom_fields` | object |  |
| `response_date` | date |  |
| `response_end_time` | date |  |
| `response_formatted` | string |  |
| `response_group` | string |  |
| `response_item` | string |  |
| `response_message` | string |  |
| `response_number` | number |  |
| `response_start_time` | date |  |
| `type` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Lome API, this operation is `GET /v1/new-community-responses/recent` (base URL `https://grow.withlome.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recent-community-responses.md) for the provider-specific parameters and requirements.

