# Recommand: Get Customer

Retrieves a customer record from Recommand.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/get-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerid` | string | yes | customerId parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customer": {
        "address": "string",
        "city": "string",
        "country": "string",
        "createdAt": "string",
        "email": "ava@example.com",
        "enterpriseNumber": "string",
        "externalId": "string",
        "id": "string",
        "name": "Ava Chen",
        "peppolAddresses": [
          "string"
        ],
        "phone": "string",
        "postalCode": "string",
        "teamId": "string",
        "updatedAt": "string",
        "vatNumber": "string"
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
| `customer` | object |  |
| `customer.address` | string |  |
| `customer.city` | string |  |
| `customer.country` | string |  |
| `customer.createdAt` | string |  |
| `customer.email` | string |  |
| `customer.enterpriseNumber` | string |  |
| `customer.externalId` | string |  |
| `customer.id` | string |  |
| `customer.name` | string |  |
| `customer.peppolAddresses` | array<string> |  |
| `customer.phone` | string |  |
| `customer.postalCode` | string |  |
| `customer.teamId` | string |  |
| `customer.updatedAt` | string |  |
| `customer.vatNumber` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Recommand API, this operation is `GET /api/v1/customers/:customerId` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

