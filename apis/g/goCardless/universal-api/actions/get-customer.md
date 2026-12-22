# GoCardless: Get Customer

Retrieves a single customer from GoCardless.

```
POST https://connect.mindcloud.co/v2/universal/apps/goCardless/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCardless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCardless/actions/get-customer/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCardless/actions/get-customer/run', {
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
| `customerId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customers": {
        "addressLine1": {},
        "addressLine2": {},
        "addressLine3": {},
        "city": {},
        "companyName": {},
        "countryCode": "string",
        "createdAt": "string",
        "danishIdentityNumber": {},
        "email": "ava@example.com",
        "familyName": "Ava Chen",
        "givenName": "Ava Chen",
        "id": "string",
        "language": "string",
        "phoneNumber": {},
        "postalCode": {},
        "region": {},
        "swedishIdentityNumber": {}
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customers.addressLine1` | object |  |
| `customers.addressLine2` | object |  |
| `customers.addressLine3` | object |  |
| `customers.city` | object |  |
| `customers.companyName` | object |  |
| `customers.countryCode` | string |  |
| `customers.createdAt` | string |  |
| `customers.danishIdentityNumber` | object |  |
| `customers.email` | string |  |
| `customers.familyName` | string |  |
| `customers.givenName` | string |  |
| `customers.id` | string |  |
| `customers.language` | string |  |
| `customers.phoneNumber` | object |  |
| `customers.postalCode` | object |  |
| `customers.region` | object |  |
| `customers.swedishIdentityNumber` | object |  |

## Native endpoint

Through the native GoCardless API, this operation is `GET /customers/:customerId` (base URL `https://api-sandbox.gocardless.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

