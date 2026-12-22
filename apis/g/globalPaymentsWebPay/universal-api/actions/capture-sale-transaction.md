# Global Payments WebPay: Capture Sale Transaction

Updates a sale transaction by capturing it in Global Payments WebPay.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/capture-sale-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Global Payments WebPay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/capture-sale-transaction/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/capture-sale-transaction/run', {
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
| `id` | string | yes | Global Payments transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": {
        "id": "string"
      },
      "amount": "string",
      "country": "string",
      "currency": "string",
      "id": "string",
      "reference": "string",
      "status": "string",
      "time_created": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action.id` | string |  |
| `amount` | string |  |
| `country` | string |  |
| `currency` | string |  |
| `id` | string |  |
| `reference` | string |  |
| `status` | string |  |
| `time_created` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Global Payments WebPay API, this operation is `POST /transactions/{id}/capture` (base URL `https://apis.globalpay.com/ucp`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-sale-transaction.md) for the provider-specific parameters and requirements.

