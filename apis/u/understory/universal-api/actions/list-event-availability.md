# Understory: List Event Availability

Retrieves event availability for an experience in Understory.

```
POST https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-event-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Understory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-event-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experienceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-event-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experienceId": "string"
    },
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
| `experienceId` | string | yes | The unique identifier of the experience to query events for. |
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
          "available": true,
          "constraints": [
            {
              "available": true,
              "cutoff_time": "2026-05-07T12:00:00.000Z",
              "remaining": 1,
              "state": "string",
              "type": "string"
            }
          ],
          "event_id": "string"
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
| `items[].available` | boolean |  |
| `items[].constraints[].available` | boolean |  |
| `items[].constraints[].cutoff_time` | date |  |
| `items[].constraints[].remaining` | number |  |
| `items[].constraints[].state` | string |  |
| `items[].constraints[].type` | string |  |
| `items[].event_id` | string |  |
| `next` | string |  |

## Native endpoint

Through the native Understory API, this operation is `GET /v1/event-availabilities` (base URL `https://api.understory.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-event-availability.md) for the provider-specific parameters and requirements.

