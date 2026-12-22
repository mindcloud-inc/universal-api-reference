# Flexport: Retrieve Booking

Retrieves a booking from your Flexport account.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexport/actions/retrieve-booking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexport/actions/retrieve-booking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexport/actions/retrieve-booking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Unique Flexport booking ID to retrieve. Example: `12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "airBooking": {},
      "bookingLineItems": {},
      "cargo": {},
      "cargoReadyDate": "2026-05-07T12:00:00.000Z",
      "consigneeEntity": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deliveryDate": "2026-05-07T12:00:00.000Z",
      "destinationAddress": {},
      "flexId": "string",
      "id": 1,
      "metadata": {},
      "name": "Ava Chen",
      "notifyParty": {},
      "oceanBooking": {},
      "originAddress": {},
      "quoteStatus": "string",
      "shipment": {},
      "shipperEntity": {},
      "specialInstructions": "string",
      "status": "string",
      "transportationMode": "string",
      "truckingBooking": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userEmail": "ava@example.com",
      "wantsBco": true,
      "wantsExportCustomsService": true,
      "wantsFlexportFreight": true,
      "wantsImportCustomsService": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `airBooking` | object |  |
| `bookingLineItems` | object |  |
| `cargo` | object |  |
| `cargoReadyDate` | date |  |
| `consigneeEntity` | object |  |
| `createdAt` | date |  |
| `deliveryDate` | date |  |
| `destinationAddress` | object |  |
| `flexId` | string |  |
| `id` | number |  |
| `metadata` | object |  |
| `name` | string |  |
| `notifyParty` | object |  |
| `oceanBooking` | object |  |
| `originAddress` | object |  |
| `quoteStatus` | string |  |
| `shipment` | object |  |
| `shipperEntity` | object |  |
| `specialInstructions` | string |  |
| `status` | string |  |
| `transportationMode` | string |  |
| `truckingBooking` | object |  |
| `updatedAt` | date |  |
| `userEmail` | string |  |
| `wantsBco` | boolean |  |
| `wantsExportCustomsService` | boolean |  |
| `wantsFlexportFreight` | boolean |  |
| `wantsImportCustomsService` | boolean |  |

## Native endpoint

Through the native Flexport API, this operation is `GET /bookings/:id` (base URL `https://api.flexport.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-booking.md) for the provider-specific parameters and requirements.

