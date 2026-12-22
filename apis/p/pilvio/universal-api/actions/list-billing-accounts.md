# Pilvio: List Billing Accounts



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-billing-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-billing-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-billing-accounts/run', {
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

Through the native Pilvio API, this operation is `GET /payment/billing_account/list` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-billing-accounts.md) for the provider-specific parameters and requirements.

