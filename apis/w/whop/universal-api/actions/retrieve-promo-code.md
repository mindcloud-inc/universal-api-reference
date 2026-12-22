# Whop: Retrieve Promo Code

Retrieves promo code details from the Whop platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-promo-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-promo-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-promo-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | string | yes | The unique identifier of the promo code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountOff": 1,
      "churnedUsersOnly": true,
      "code": "string",
      "company": {
        "id": "string",
        "title": "string"
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "duration": "string",
      "existingMembershipsOnly": true,
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "newUsersOnly": true,
      "onePerCustomer": true,
      "product": {
        "id": "string",
        "title": "string"
      },
      "promoDurationMonths": 1,
      "promoType": "string",
      "status": "string",
      "stock": 1,
      "unlimitedStock": true,
      "uses": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountOff` | number |  |
| `churnedUsersOnly` | boolean |  |
| `code` | string |  |
| `company` | object |  |
| `company.id` | string |  |
| `company.title` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `duration` | string |  |
| `existingMembershipsOnly` | boolean |  |
| `expiresAt` | date |  |
| `id` | string |  |
| `newUsersOnly` | boolean |  |
| `onePerCustomer` | boolean |  |
| `product` | object |  |
| `product.id` | string |  |
| `product.title` | string |  |
| `promoDurationMonths` | number |  |
| `promoType` | string |  |
| `status` | string |  |
| `stock` | number |  |
| `unlimitedStock` | boolean |  |
| `uses` | number |  |

## Native endpoint

Through the native Whop API, this operation is `GET /api/v1/promo_codes/:id` (base URL `https://api.whop.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-promo-code.md) for the provider-specific parameters and requirements.

