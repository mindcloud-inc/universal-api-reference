# Channex: List Booking Revisions

Retrieves booking revisions from your Channex account.

```
POST https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-booking-revisions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channex `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-booking-revisions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-booking-revisions/run', {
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

Through the native Channex API, this operation is `GET /booking_revisions` (base URL `https://staging.channex.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-booking-revisions.md) for the provider-specific parameters and requirements.

