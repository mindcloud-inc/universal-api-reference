# Kladana: Get Counterparty Indicators

Retrieves counterparty indicators report from Kladana.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-counterparty-indicators/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-counterparty-indicators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-counterparty-indicators/run', {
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
      "balance": 1,
      "code": "string",
      "counterparty": {},
      "email": "ava@example.com",
      "firstDemandDate": "2026-05-07T12:00:00.000Z",
      "lastDemandDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "paymentsAmount": 1,
      "phone": "string",
      "profit": 1,
      "returnsAmount": 1,
      "salesAmount": 1,
      "shippedAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number | Counterparty balance. |
| `code` | string | Internal code. |
| `counterparty` | object | Counterparty reference. |
| `email` | string | Email address. |
| `firstDemandDate` | date | First shipment date. |
| `lastDemandDate` | date | Last shipment date. |
| `name` | string | Counterparty name. |
| `paymentsAmount` | number | Payments amount. |
| `phone` | string | Phone number. |
| `profit` | number | Profit amount. |
| `returnsAmount` | number | Returns amount. |
| `salesAmount` | number | Sales amount. |
| `shippedAmount` | number | Shipped amount. |

## Native endpoint

Through the native Kladana API, this operation is `GET /report/counterparty` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-counterparty-indicators.md) for the provider-specific parameters and requirements.

