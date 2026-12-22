# OPN: Update Customer Card

Updates an existing customer card in OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/update-customer-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/update-customer-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cardId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/update-customer-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cardId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cardId` | string | yes | The card ID to update. |
| `id` | string | yes | The customer ID that owns the card. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bank": "string",
      "brand": "string",
      "city": "string",
      "country": "string",
      "created_at": "string",
      "deleted": true,
      "expiration_month": 1,
      "expiration_year": 1,
      "financing": "string",
      "fingerprint": "string",
      "first_digits": "string",
      "id": "string",
      "last_digits": "string",
      "livemode": true,
      "location": "string",
      "name": "Ava Chen",
      "object": "string",
      "phone_number": "string",
      "postal_code": "string",
      "security_code_check": true,
      "state": "string",
      "street1": "string",
      "street2": "string",
      "tokenization_method": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bank` | string |  |
| `brand` | string |  |
| `city` | string |  |
| `country` | string |  |
| `created_at` | string |  |
| `deleted` | boolean |  |
| `expiration_month` | number |  |
| `expiration_year` | number |  |
| `financing` | string |  |
| `fingerprint` | string |  |
| `first_digits` | string |  |
| `id` | string |  |
| `last_digits` | string |  |
| `livemode` | boolean |  |
| `location` | string |  |
| `name` | string |  |
| `object` | string |  |
| `phone_number` | string |  |
| `postal_code` | string |  |
| `security_code_check` | boolean |  |
| `state` | string |  |
| `street1` | string |  |
| `street2` | string |  |
| `tokenization_method` | string |  |

## Native endpoint

Through the native OPN API, this operation is `PATCH /customers/:id/cards/:cardId` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-customer-card.md) for the provider-specific parameters and requirements.

