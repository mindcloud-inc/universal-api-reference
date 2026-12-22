# Monetizze: Calculate Checkout Installments

Retrieves transparent checkout installment options from Monetizze.

```
POST https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/calculate-checkout-installments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monetizze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/calculate-checkout-installments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ctk": "string",
    "reference": "string",
    "value": 1,
    "maxInstallments": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/calculate-checkout-installments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ctk": "string",
      "reference": "string",
      "value": 1,
      "maxInstallments": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ctk` | string | yes | Checkout transparent CTK environment key. |
| `reference` | string | yes | Product checkout reference used by Monetizze. |
| `value` | number | yes | Order value used to calculate installments. |
| `maxInstallments` | number | yes | Maximum number of installments to calculate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "msg": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `msg` | string | Installment calculation message returned by Monetizze. |
| `status` | number | Installment calculation status returned by Monetizze. |

## Native endpoint

Through the native Monetizze API, this operation is `POST https://app.monetizze.com.br/checkout/transparente/parcelamento` (base URL `https://api.monetizze.com.br/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-checkout-installments.md) for the provider-specific parameters and requirements.

