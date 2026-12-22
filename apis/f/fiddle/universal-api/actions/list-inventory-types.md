# Fiddle: List Inventory Types

Retrieves inventory type records from Fiddle.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-inventory-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiddle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-inventory-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-inventory-types/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "accountingCategory": "string",
      "billOfMaterialDefaultMeasurementUnit": {},
      "billOfMaterialDefaultMeasurementUnitId": {},
      "billOfMaterialType": {},
      "changeable": true,
      "createdAt": "string",
      "defaultMeasurementUnit": {
        "abbreviation": "string",
        "description": "string",
        "id": "string",
        "name": "Ava Chen",
        "unitType": "string"
      },
      "defaultMeasurementUnitId": "string",
      "description": "string",
      "hasBillOfMaterial": true,
      "hasFormula": true,
      "id": "string",
      "name": "Ava Chen",
      "prefix": "string",
      "recordType": {},
      "recordTypeId": {},
      "sortIndex": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `accountingCategory` | string |  |
| `billOfMaterialDefaultMeasurementUnit` | object |  |
| `billOfMaterialDefaultMeasurementUnitId` | object |  |
| `billOfMaterialType` | object |  |
| `changeable` | boolean |  |
| `createdAt` | string |  |
| `defaultMeasurementUnit.abbreviation` | string |  |
| `defaultMeasurementUnit.description` | string |  |
| `defaultMeasurementUnit.id` | string |  |
| `defaultMeasurementUnit.name` | string |  |
| `defaultMeasurementUnit.unitType` | string |  |
| `defaultMeasurementUnitId` | string |  |
| `description` | string |  |
| `hasBillOfMaterial` | boolean |  |
| `hasFormula` | boolean |  |
| `id` | string |  |
| `name` | string |  |
| `prefix` | string |  |
| `recordType` | object |  |
| `recordTypeId` | object |  |
| `sortIndex` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Fiddle API, this operation is `GET /inventory-types` (base URL `https://fiddle.io/rest/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inventory-types.md) for the provider-specific parameters and requirements.

