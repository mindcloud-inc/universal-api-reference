# Quantum Digital: Delete Payment Method



```
POST https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/delete-payment-method/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantum Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/delete-payment-method/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/delete-payment-method/run', {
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
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the payment method was deleted successfully. |

## Native endpoint

Through the native Quantum Digital API, this operation is `DELETE /devplatform/billing/:dashboardAccountId/paymentmethods` (base URL `https://api.quantumdigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-payment-method.md) for the provider-specific parameters and requirements.

