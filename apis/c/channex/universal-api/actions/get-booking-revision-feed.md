# Channex: Get Booking Revision Feed

Retrieves the booking revision feed from Channex.

```
POST https://connect.mindcloud.co/v2/universal/apps/channex/actions/get-booking-revision-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channex/actions/get-booking-revision-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channex/actions/get-booking-revision-feed/run', {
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
| `propertyId` | string | no | Optional property UUID to scope the booking revision feed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "attributes": {
            "amount": "string",
            "arrival_date": "2026-05-07T12:00:00.000Z",
            "booking_id": "string",
            "currency": "string",
            "departure_date": "2026-05-07T12:00:00.000Z",
            "property_id": "string",
            "status": "string"
          },
          "id": "string",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].attributes.amount` | string |  |
| `data[].attributes.arrival_date` | date |  |
| `data[].attributes.booking_id` | string |  |
| `data[].attributes.currency` | string |  |
| `data[].attributes.departure_date` | date |  |
| `data[].attributes.property_id` | string |  |
| `data[].attributes.status` | string |  |
| `data[].id` | string |  |
| `data[].type` | string |  |

## Native endpoint

Through the native Channex API, this operation is `GET /booking_revisions/feed` (base URL `https://staging.channex.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-booking-revision-feed.md) for the provider-specific parameters and requirements.

