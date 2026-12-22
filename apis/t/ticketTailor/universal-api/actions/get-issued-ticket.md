# Ticket Tailor: Get Issued Ticket

Retrieves an issued ticket from Ticket Tailor.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-issued-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticket Tailor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-issued-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "issuedTicketId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-issued-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "issuedTicketId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `issuedTicketId` | string | yes | Ticket Tailor issued ticket ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addOnId": "string",
      "barcode": "string",
      "barcodeUrl": "https://example.com",
      "checkedIn": "string",
      "createdAt": 1,
      "customQuestions": [
        {
          "answer": "string",
          "question": "string"
        }
      ],
      "description": "string",
      "email": "ava@example.com",
      "eventId": "string",
      "eventSeriesId": "string",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "groupTicketBarcode": "string",
      "id": "string",
      "lastName": "Chen",
      "listedCurrency": {
        "baseMultiplier": 1,
        "code": "string"
      },
      "listedPrice": 1,
      "object": "string",
      "orderId": "string",
      "qrCodeUrl": "https://example.com",
      "reference": "string",
      "reservation": "string",
      "source": "string",
      "status": "string",
      "ticketTypeId": "string",
      "updatedAt": 1,
      "voidedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addOnId` | string | A unique identifier for the associated product |
| `barcode` | string | Barcode text value |
| `barcodeUrl` | string | URL to barcode image |
| `checkedIn` | string | Returns whether or not issued ticket is checked in |
| `createdAt` | number | Timestamp when issued ticket was created |
| `customQuestions` | array<object> | Buyer provided answers to custom questions in checkout |
| `customQuestions[].answer` | string |  |
| `customQuestions[].question` | string |  |
| `description` | string |  |
| `email` | string | The order email address |
| `eventId` | string | ID of the event issued ticket belongs to |
| `eventSeriesId` | string | ID of the event series the issued ticket belongs to |
| `firstName` | string | First name of attendee |
| `fullName` | string | Full name of attendee |
| `groupTicketBarcode` | string | Barcode for group ticket, if it is part of one |
| `id` | string | A unique identifier for the issued ticket |
| `lastName` | string | Last name of attendee |
| `listedCurrency` | object | List currency of the ticket type at the time of purchase |
| `listedCurrency.baseMultiplier` | number |  |
| `listedCurrency.code` | string |  |
| `listedPrice` | number | List price of the ticket type at the time of purchase |
| `object` | string |  |
| `orderId` | string | A unique identifier for the order |
| `qrCodeUrl` | string | URL to QR code image |
| `reference` | string | An external reference for imported tickets (via the API or Dashboard) |
| `reservation` | string | Reservation from seating chart where applicable |
| `source` | string |  |
| `status` | string |  |
| `ticketTypeId` | string | ID of the ticket type |
| `updatedAt` | number | Timestamp when issued ticket was last updated |
| `voidedAt` | number | Timestamp when issued ticket was voided |

## Native endpoint

Through the native Ticket Tailor API, this operation is `GET /v1/issued_tickets/:issued_ticket_id` (base URL `https://api.tickettailor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-issued-ticket.md) for the provider-specific parameters and requirements.

