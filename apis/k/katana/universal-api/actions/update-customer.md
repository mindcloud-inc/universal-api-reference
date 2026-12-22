# Katana: Update Customer

Updates an existing customer in Katana.

```
POST https://connect.mindcloud.co/v2/universal/apps/katana/actions/update-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Katana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/katana/actions/update-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/katana/actions/update-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Customer id |
| `name` | string | yes |  |
| `firstName` | string | no |  |
| `lastName` | string | no |  |
| `company` | string | no |  |
| `email` | string | no |  |
| `phone` | string | no |  |
| `currency` | string | no | The customer’s currency (ISO 4217). |
| `referenceId` | string | no |  |
| `category` | string | no |  |
| `comment` | string | no |  |
| `discountRate` | number | no |  |
| `defaultShippingId` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "comment": "string",
      "company": "string",
      "createdAt": "string",
      "currency": "string",
      "defaultBillingId": 1,
      "defaultShippingId": 1,
      "deletedAt": "string",
      "discountRate": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "name": "Ava Chen",
      "phone": "string",
      "referenceId": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `comment` | string |  |
| `company` | string |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `defaultBillingId` | number |  |
| `defaultShippingId` | number |  |
| `deletedAt` | string |  |
| `discountRate` | number |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `referenceId` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Katana API, this operation is `PATCH /customers/:id` (base URL `https://api.katanamrp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-customer.md) for the provider-specific parameters and requirements.

