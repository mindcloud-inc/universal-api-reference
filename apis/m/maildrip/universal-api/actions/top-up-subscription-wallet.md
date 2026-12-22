# Maildrip: Top up subscription wallet



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/top-up-subscription-wallet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/top-up-subscription-wallet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/top-up-subscription-wallet/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `quantity` | number | no | The quantity of credits to top up |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientSecret": "string",
      "message": "string",
      "paymentIntentId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientSecret` | string |  |
| `message` | string |  |
| `paymentIntentId` | string |  |

## Native endpoint

Through the native Maildrip API, this operation is `POST /api/v1/payment/stripe/topup` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/top-up-subscription-wallet.md) for the provider-specific parameters and requirements.

