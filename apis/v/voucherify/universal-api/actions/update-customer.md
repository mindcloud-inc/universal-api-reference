# Voucherify: Update Customer

Updates an existing customer in Voucherify.

```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/update-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/update-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/update-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | Voucherify customer identifier. |
| `name` | string | no | Updated customer display name. |
| `email` | string | no | Updated customer email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "createdAt": "string",
      "description": "string",
      "email": "ava@example.com",
      "id": "string",
      "loyalty": {},
      "metadata": {},
      "name": "Ava Chen",
      "object": "string",
      "referrals": {},
      "sourceId": "string",
      "summary": {},
      "systemMetadata": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `createdAt` | string |  |
| `description` | string |  |
| `email` | string |  |
| `id` | string |  |
| `loyalty` | object |  |
| `metadata` | object |  |
| `name` | string |  |
| `object` | string |  |
| `referrals` | object |  |
| `sourceId` | string |  |
| `summary` | object |  |
| `systemMetadata` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Voucherify API, this operation is `PUT /customers/:customerId` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-customer.md) for the provider-specific parameters and requirements.

