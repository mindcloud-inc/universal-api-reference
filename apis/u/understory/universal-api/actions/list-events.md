# Understory: List Events

Retrieves events from Understory.

```
POST https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Understory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-events/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | no | Filter events starting from this local date-time. |
| `to` | date | no | Filter events up to this local date-time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "capacity": {
            "reserved": 1,
            "total": 1
          },
          "created_at": "2026-05-07T12:00:00.000Z",
          "experience_id": "string",
          "id": "string",
          "sessions": [
            {
              "end_time": "string",
              "id": "string",
              "languages": [
                [
                  "string"
                ]
              ],
              "location_id": "string",
              "start_time": "string",
              "timezone": "string"
            }
          ],
          "state": "string",
          "updated_at": "2026-05-07T12:00:00.000Z",
          "visibility": "string"
        }
      ],
      "next": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].capacity.reserved` | number |  |
| `items[].capacity.total` | number |  |
| `items[].created_at` | date |  |
| `items[].experience_id` | string |  |
| `items[].id` | string |  |
| `items[].sessions[].end_time` | string |  |
| `items[].sessions[].id` | string |  |
| `items[].sessions[].languages[]` | array<string> |  |
| `items[].sessions[].location_id` | string |  |
| `items[].sessions[].start_time` | string |  |
| `items[].sessions[].timezone` | string |  |
| `items[].state` | string |  |
| `items[].updated_at` | date |  |
| `items[].visibility` | string |  |
| `next` | string |  |

## Native endpoint

Through the native Understory API, this operation is `GET /v1/events` (base URL `https://api.understory.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

