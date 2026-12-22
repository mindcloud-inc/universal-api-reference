# Beds24: List Booking Invoices

Retrieves booking invoices from Beds24.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-invoices/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "invoiceDate": "2026-05-07T12:00:00.000Z",
      "invoiceId": 1,
      "invoiceItems": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invoiceDate` | date |  |
| `invoiceId` | number |  |
| `invoiceItems` | array<object> |  |

## Native endpoint

Through the native Beds24 API, this operation is `GET /bookings/invoices` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booking-invoices.md) for the provider-specific parameters and requirements.

