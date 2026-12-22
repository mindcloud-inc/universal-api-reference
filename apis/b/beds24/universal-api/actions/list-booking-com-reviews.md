# Beds24: List Booking.com Reviews

Retrieves Booking.com reviews from Beds24.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-com-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-com-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "propertyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-com-reviews/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "propertyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Lower bound timestamp or date for Booking.com reviews. |
| `propertyId` | number | yes | Beds24 property ID whose Booking.com reviews should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": {},
      "created_timestamp": "2026-05-07T12:00:00.000Z",
      "reservation_id": "string",
      "review_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | object | Review content object. |
| `created_timestamp` | date | Review creation timestamp. |
| `reservation_id` | string | Associated reservation identifier. |
| `review_id` | string | Booking.com review identifier. |

## Native endpoint

Through the native Beds24 API, this operation is `GET /channels/booking/reviews` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booking-com-reviews.md) for the provider-specific parameters and requirements.

