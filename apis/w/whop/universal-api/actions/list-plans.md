# Whop: List Plans

Retrieves subscription plans from Whop for a company.

```
POST https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-plans/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | The unique identifier of the company to list plans for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {
        "id": "string",
        "title": "string"
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "id": "string",
      "initialPrice": 1,
      "internalNotes": "string",
      "memberCount": 1,
      "planType": "string",
      "product": {
        "id": "string",
        "title": "string"
      },
      "purchaseUrl": "https://example.com",
      "releaseMethod": "string",
      "renewalPrice": 1,
      "stock": 1,
      "unlimitedStock": true,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |
| `company.id` | string |  |
| `company.title` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `id` | string |  |
| `initialPrice` | number |  |
| `internalNotes` | string |  |
| `memberCount` | number |  |
| `planType` | string |  |
| `product` | object |  |
| `product.id` | string |  |
| `product.title` | string |  |
| `purchaseUrl` | string |  |
| `releaseMethod` | string |  |
| `renewalPrice` | number |  |
| `stock` | number |  |
| `unlimitedStock` | boolean |  |
| `updatedAt` | date |  |
| `visibility` | string |  |

## Native endpoint

Through the native Whop API, this operation is `GET /api/v1/plans` (base URL `https://api.whop.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-plans.md) for the provider-specific parameters and requirements.

