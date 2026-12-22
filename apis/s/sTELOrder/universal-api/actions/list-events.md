# STEL Order: List Events

Retrieves a list of events from STEL Order.

```
POST https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STEL Order `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "all-day": true,
      "calendar-id": 1,
      "calendar-path": "string",
      "creator-id": 1,
      "creator-path": "string",
      "deleted": true,
      "end-date": "string",
      "event-state": "string",
      "event-type-id": 1,
      "event-type-path": "string",
      "id": 1,
      "path": "string",
      "start-date": "string",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `all-day` | boolean |  |
| `calendar-id` | number |  |
| `calendar-path` | string |  |
| `creator-id` | number |  |
| `creator-path` | string |  |
| `deleted` | boolean |  |
| `end-date` | string |  |
| `event-state` | string |  |
| `event-type-id` | number |  |
| `event-type-path` | string |  |
| `id` | number |  |
| `path` | string |  |
| `start-date` | string |  |
| `subject` | string |  |

## Native endpoint

Through the native STEL Order API, this operation is `GET /events` (base URL `https://app.stelorder.com/app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

