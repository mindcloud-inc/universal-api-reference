# Centerpoint: List Products



```
POST https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centerpoint `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-products/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-products/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields[production]` | string | no |  |
| `fields[files]` | string | no |  |
| `fields[products]` | string | no |  |
| `include` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "accountId": 1,
        "approvedAt": {},
        "budgetedAt": {},
        "buildingDivisionId": 1,
        "completedAt": {},
        "corrected": "string",
        "correctedAt": "string",
        "correction": "string",
        "cost": 1,
        "createdAt": "string",
        "deletedAt": {},
        "description": "string",
        "fileId": 1,
        "hideFromInvoice": 1,
        "isBudgeted": true,
        "isCorrected": true,
        "locations": [
          [
            "string"
          ]
        ],
        "locationsLatLong": [
          {}
        ],
        "name": "Ava Chen",
        "pinAerialId": {},
        "pinLocations": {},
        "price": 1,
        "priority": 1,
        "productTemplateId": 1,
        "quantity": 1,
        "unitCost": 1,
        "unitPrice": 1,
        "units": "string",
        "updatedAt": "string"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.accountId` | number |  |
| `attributes.approvedAt` | object |  |
| `attributes.budgetedAt` | object |  |
| `attributes.buildingDivisionId` | number |  |
| `attributes.completedAt` | object |  |
| `attributes.corrected` | string |  |
| `attributes.correctedAt` | string |  |
| `attributes.correction` | string |  |
| `attributes.cost` | number |  |
| `attributes.createdAt` | string |  |
| `attributes.deletedAt` | object |  |
| `attributes.description` | string |  |
| `attributes.fileId` | number |  |
| `attributes.hideFromInvoice` | number |  |
| `attributes.isBudgeted` | boolean |  |
| `attributes.isCorrected` | boolean |  |
| `attributes.locations` | array<array> |  |
| `attributes.locationsLatLong` | array<object> |  |
| `attributes.name` | string |  |
| `attributes.pinAerialId` | object |  |
| `attributes.pinLocations` | object |  |
| `attributes.price` | number |  |
| `attributes.priority` | number |  |
| `attributes.productTemplateId` | number |  |
| `attributes.quantity` | number |  |
| `attributes.unitCost` | number |  |
| `attributes.unitPrice` | number |  |
| `attributes.units` | string |  |
| `attributes.updatedAt` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Centerpoint API, this operation is `GET products` (base URL `https://api.centerpointconnect.io/centerpoint/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

