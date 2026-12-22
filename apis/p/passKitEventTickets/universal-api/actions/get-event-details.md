# PassKit Event Tickets: Get Event Details

Retrieves an event by start date and venue from PassKit.

```
POST https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/get-event-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PassKit Event Tickets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/get-event-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/get-event-details/run', {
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
| `productionId` | string | no | Filter event details by production id. |
| `productionUid` | string | no | Filter event details by production uid. |
| `scheduledStartDate` | string | no | Filter event details by scheduled start date. |
| `venueId` | string | no | Filter event details by venue id. |
| `venueUid` | string | no | Filter event details by venue uid. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "eventId": "string",
      "id": "string",
      "name": "Ava Chen",
      "scheduledStartDate": "string",
      "uid": "string",
      "venueId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `eventId` | string |  |
| `id` | string |  |
| `name` | string |  |
| `scheduledStartDate` | string |  |
| `uid` | string |  |
| `venueId` | string |  |

## Native endpoint

Through the native PassKit Event Tickets API, this operation is `GET /eventTickets/event/details` (base URL `https://api.pub2.passkit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-details.md) for the provider-specific parameters and requirements.

