# Ascora: Get Customer

Retrieves a customer from Ascora.

```
POST https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ascora `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-customer/run', {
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
| `id` | string | no | Ascora customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customer": {
        "companyName": "Ava Chen",
        "contactFirstName": "Ava",
        "contactLastName": "Chen",
        "customerId": "string",
        "customerType": {
          "name": "Ava Chen"
        },
        "emailAddress": "ava@example.com",
        "leadSource": {
          "name": "Ava Chen"
        },
        "mobileNumber": "string",
        "phoneNumber": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customer.companyName` | string | Customer company name. |
| `customer.contactFirstName` | string | Primary contact first name. |
| `customer.contactLastName` | string | Primary contact last name. |
| `customer.customerId` | string | Ascora customer ID. |
| `customer.customerType.name` | string | Customer type name. |
| `customer.emailAddress` | string | Customer email address. |
| `customer.leadSource.name` | string | Lead source name. |
| `customer.mobileNumber` | string | Customer mobile number. |
| `customer.phoneNumber` | string | Customer phone number. |
| `success` | boolean | Whether Ascora returned the customer. |

## Native endpoint

Through the native Ascora API, this operation is `GET /Customers/Customer/{{id}}` (base URL `https://api.ascora.com.au`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

