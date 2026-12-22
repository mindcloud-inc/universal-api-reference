# pretix: Get Invoice

Retrieves an invoice from pretix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizer": "string",
    "event": "string",
    "invoice": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizer": "string",
      "event": "string",
      "invoice": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizer` | string | yes | pretix organizer slug. |
| `event` | string | yes | pretix event slug. |
| `invoice` | string | yes | pretix invoice number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "datetime": "string",
      "event": "string",
      "invoiceFrom": "string",
      "invoiceFromCity": "string",
      "invoiceFromCountry": "string",
      "invoiceFromName": "Ava Chen",
      "invoiceFromZipcode": "string",
      "invoiceToName": "Ava Chen",
      "isCancellation": true,
      "number": "string",
      "order": "string",
      "total": "string",
      "transmissionType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `datetime` | string |  |
| `event` | string |  |
| `invoiceFrom` | string |  |
| `invoiceFromCity` | string |  |
| `invoiceFromCountry` | string |  |
| `invoiceFromName` | string |  |
| `invoiceFromZipcode` | string |  |
| `invoiceToName` | string |  |
| `isCancellation` | boolean |  |
| `number` | string |  |
| `order` | string |  |
| `total` | string |  |
| `transmissionType` | string |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/events/:event/invoices/:invoice/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

