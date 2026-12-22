# Amazon Seller: Get Inbound Plan

Retrieves an inbound plan from Amazon Seller.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-inbound-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazon Seller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-inbound-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inboundPlanId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-inbound-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inboundPlanId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inboundPlanId` | string | yes | Identifier for an inbound plan. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "inboundPlanId": "string",
      "lastUpdatedAt": "string",
      "marketplaceIds": [
        "string"
      ],
      "name": "Ava Chen",
      "sourceAddress": {
        "addressLine1": "string",
        "addressLine2": "string",
        "city": "string",
        "companyName": "Ava Chen",
        "countryCode": "string",
        "email": "ava@example.com",
        "name": "Ava Chen",
        "phoneNumber": "string",
        "postalCode": "string",
        "stateOrProvinceCode": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `inboundPlanId` | string |  |
| `lastUpdatedAt` | string |  |
| `marketplaceIds[]` | string |  |
| `name` | string |  |
| `sourceAddress.addressLine1` | string |  |
| `sourceAddress.addressLine2` | string |  |
| `sourceAddress.city` | string |  |
| `sourceAddress.companyName` | string |  |
| `sourceAddress.countryCode` | string |  |
| `sourceAddress.email` | string |  |
| `sourceAddress.name` | string |  |
| `sourceAddress.phoneNumber` | string |  |
| `sourceAddress.postalCode` | string |  |
| `sourceAddress.stateOrProvinceCode` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Amazon Seller API, this operation is `GET inbound/fba/2024-03-20/inboundPlans/:inboundPlanId` (base URL `https://{{credentials.environment}}-{{credentials.region}}.amazon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inbound-plan.md) for the provider-specific parameters and requirements.

