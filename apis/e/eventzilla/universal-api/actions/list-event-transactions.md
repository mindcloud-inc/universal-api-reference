# Eventzilla: List Event Transactions

Retrieves transactions for an event from Eventzilla.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/list-event-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventzilla `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/list-event-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/list-event-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": 1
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
| `eventId` | number | yes | The Eventzilla event identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "buyerFirstName": "Ava",
      "buyerLastName": "Chen",
      "checkoutId": 1,
      "comments": "string",
      "email": "ava@example.com",
      "eventDate": "2026-05-07T12:00:00.000Z",
      "eventId": 1,
      "eventzillaFee": 1,
      "paymentType": "string",
      "promoCode": "string",
      "refno": "string",
      "ticketsInTransaction": 1,
      "title": "string",
      "transactionAmount": 1,
      "transactionDate": "2026-05-07T12:00:00.000Z",
      "transactionDiscount": 1,
      "transactionStatus": "string",
      "transactionTax": 1,
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `buyerFirstName` | string |  |
| `buyerLastName` | string |  |
| `checkoutId` | number |  |
| `comments` | string |  |
| `email` | string |  |
| `eventDate` | date |  |
| `eventId` | number |  |
| `eventzillaFee` | number |  |
| `paymentType` | string |  |
| `promoCode` | string |  |
| `refno` | string |  |
| `ticketsInTransaction` | number |  |
| `title` | string |  |
| `transactionAmount` | number |  |
| `transactionDate` | date |  |
| `transactionDiscount` | number |  |
| `transactionStatus` | string |  |
| `transactionTax` | number |  |
| `userId` | number |  |

## Native endpoint

Through the native Eventzilla API, this operation is `GET /events/:eventid/transactions` (base URL `https://www.eventzillaapi.net/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-event-transactions.md) for the provider-specific parameters and requirements.

