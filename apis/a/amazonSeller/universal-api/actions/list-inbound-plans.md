# Amazon Seller: List Inbound Plans

Retrieves inbound plans from Amazon Seller.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/list-inbound-plans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazon Seller `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/list-inbound-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/list-inbound-plans/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | list<string> | no | The status of an inbound plan. |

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
        "city": "string",
        "countryCode": "string",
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
| `sourceAddress.city` | string |  |
| `sourceAddress.countryCode` | string |  |
| `sourceAddress.name` | string |  |
| `sourceAddress.phoneNumber` | string |  |
| `sourceAddress.postalCode` | string |  |
| `sourceAddress.stateOrProvinceCode` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Amazon Seller API, this operation is `GET inbound/fba/2024-03-20/inboundPlans` (base URL `https://{{credentials.environment}}-{{credentials.region}}.amazon.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inbound-plans.md) for the provider-specific parameters and requirements.

