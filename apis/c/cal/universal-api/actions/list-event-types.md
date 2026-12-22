# Cal.com: List Event Types

Retrieves event types from Cal.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/cal/actions/list-event-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cal.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cal/actions/list-event-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cal/actions/list-event-types/run', {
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
| `eventSlug` | list | no | Filter event types by event slug. |
| `orgId` | number | no | Organization ID filter. |
| `orgSlug` | string | no | Organization slug filter. |
| `sortCreatedAt` | list | no | Sort direction for creation timestamp (`asc` or `desc`). One of: `asc`, `desc`. |
| `username` | string | no | Filter event types for a single username. |
| `usernames` | string | no | Comma-separated usernames for team/event type lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookingUrl": "https://example.com",
      "currency": "string",
      "description": "string",
      "hidden": true,
      "id": 1,
      "lengthInMinutes": 1,
      "locations": [
        {}
      ],
      "metadata": {},
      "scheduleId": 1,
      "slug": "string",
      "title": "string",
      "users": [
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
| `bookingUrl` | string |  |
| `currency` | string |  |
| `description` | string |  |
| `hidden` | boolean |  |
| `id` | number |  |
| `lengthInMinutes` | number |  |
| `locations` | array<object> |  |
| `metadata` | object |  |
| `scheduleId` | number |  |
| `slug` | string |  |
| `title` | string |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Cal.com API, this operation is `GET /event-types` (base URL `https://api.cal.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-types.md) for the provider-specific parameters and requirements.

