# Pilvio: Get Billing Account Details



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-billing-account-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-billing-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "billingAccountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-billing-account-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "billingAccountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `billingAccountId` | string | yes | Billing account ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalData": "string",
      "addressLine1": "string",
      "allowDebt": true,
      "canPay": true,
      "city": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalData` | string |  |
| `addressLine1` | string |  |
| `allowDebt` | boolean |  |
| `canPay` | boolean |  |
| `city` | string |  |

## Native endpoint

Through the native Pilvio API, this operation is `GET /payment/billing_account` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billing-account-details.md) for the provider-specific parameters and requirements.

