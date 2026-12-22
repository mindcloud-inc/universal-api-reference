# Escrow.com: Get Current Customer

Retrieves current customer details from Escrow.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/get-current-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Escrow.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/get-current-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/get-current-customer/run', {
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
      "accountType": "string",
      "company": {},
      "customerEmailVerification": {},
      "electronicVerification": {},
      "email": "ava@example.com",
      "id": 1,
      "verification": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountType` | string | Escrow.com account type. |
| `company` | object | Company details for the account. |
| `customerEmailVerification` | object | Email verification details. |
| `electronicVerification` | object | Electronic verification details and supported document configuration. |
| `email` | string | Customer email address. |
| `id` | number | Escrow.com customer ID. |
| `verification` | object | Verification status details. |

## Native endpoint

Through the native Escrow.com API, this operation is `GET /customer/me` (base URL `https://api.escrow-sandbox.com/2017-09-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-customer.md) for the provider-specific parameters and requirements.

