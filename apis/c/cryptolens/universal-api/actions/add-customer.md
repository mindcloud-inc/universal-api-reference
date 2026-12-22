# Cryptolens: Add Customer

Creates a new customer in Cryptolens.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/add-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptolens `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/add-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "email": "ava@example.com",
    "companyName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/add-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "email": "ava@example.com",
      "companyName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | The customer name. |
| `email` | string | yes | The customer email. |
| `companyName` | string | yes | The customer company name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerId": 1,
      "secret": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerId` | number | Add Customer response field `customerId` from Cryptolens docs example. |
| `secret` | string | Add Customer response field `secret` from Cryptolens docs example. |

## Native endpoint

Through the native Cryptolens API, this operation is `GET /api/customer/AddCustomer` (base URL `https://api.cryptolens.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-customer.md) for the provider-specific parameters and requirements.

