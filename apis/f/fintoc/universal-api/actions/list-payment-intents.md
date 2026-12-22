# Fintoc: List Payment Intents

Retrieves payment intents from Fintoc.

```
POST https://connect.mindcloud.co/v2/universal/apps/fintoc/actions/list-payment-intents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fintoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fintoc/actions/list-payment-intents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fintoc/actions/list-payment-intents/run', {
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
      "amount": 1,
      "created_at": "string",
      "currency": "string",
      "id": "string",
      "mode": "string",
      "object": "string",
      "recipient_account": {},
      "reference_id": "string",
      "sender_account": {},
      "status": "string",
      "transaction_date": "string",
      "widget_token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `created_at` | string |  |
| `currency` | string |  |
| `id` | string |  |
| `mode` | string |  |
| `object` | string |  |
| `recipient_account` | object |  |
| `reference_id` | string |  |
| `sender_account` | object |  |
| `status` | string |  |
| `transaction_date` | string |  |
| `widget_token` | string |  |

## Native endpoint

Through the native Fintoc API, this operation is `GET /v1/payment_intents` (base URL `https://api.fintoc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-intents.md) for the provider-specific parameters and requirements.

