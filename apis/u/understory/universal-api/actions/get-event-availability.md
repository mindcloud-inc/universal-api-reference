# Understory: Get Event Availability

Retrieves event availability from Understory.

```
POST https://connect.mindcloud.co/v2/universal/apps/understory/actions/get-event-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Understory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/get-event-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/understory/actions/get-event-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | The unique identifier of the event. |

## Response

```json
{
  "success": true,
  "data": [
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
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |
| `constraints[].available` | boolean |  |
| `constraints[].cutoff_time` | date |  |
| `constraints[].remaining` | number |  |
| `constraints[].state` | string |  |
| `constraints[].type` | string |  |
| `event_id` | string |  |

## Native endpoint

Through the native Understory API, this operation is `GET /v1/event-availabilities/{{eventId}}` (base URL `https://api.understory.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-availability.md) for the provider-specific parameters and requirements.

