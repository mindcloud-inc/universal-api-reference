# Gift Up: Get Report Transaction



```
POST https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/get-report-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gift Up `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/get-report-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/get-report-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "eventOccuredAtLocationId": "string",
      "eventOccuredOn": "2026-05-07T12:00:00.000Z",
      "eventType": "string",
      "giftCard": {},
      "giftUpFee": 1,
      "id": "string",
      "metadata": {},
      "orderDetails": {},
      "orderId": "string",
      "reason": "string",
      "referrer": "string",
      "whoEmail": "ava@example.com",
      "whoName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `eventOccuredAtLocationId` | string |  |
| `eventOccuredOn` | date |  |
| `eventType` | string |  |
| `giftCard` | object |  |
| `giftUpFee` | number |  |
| `id` | string |  |
| `metadata` | object |  |
| `orderDetails` | object |  |
| `orderId` | string |  |
| `reason` | string |  |
| `referrer` | string |  |
| `whoEmail` | string |  |
| `whoName` | string |  |

## Native endpoint

Through the native Gift Up API, this operation is `GET /reports/transactions/:id` (base URL `https://api.giftup.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report-transaction.md) for the provider-specific parameters and requirements.

