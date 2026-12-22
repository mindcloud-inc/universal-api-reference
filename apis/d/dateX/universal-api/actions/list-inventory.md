# DateX (Legacy): List Inventory



```
POST https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX (Legacy) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "warehouse": "string",
    "filters.project": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-inventory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "warehouse": "string",
      "filters.project": "string"
    },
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
| `filters.owner` | string | no |  |
| `warehouse` | string | yes |  |
| `filters` | object<object> | no |  |
| `filters.project` | string | yes |  |
| `filters.material` | string | no |  |
| `outputWeightUOM` | string | no |  |
| `filters.lot` | string | no |  |
| `filters.vendorLot` | string | no |  |
| `filters.upc` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isFixedWeight": true,
      "licensePlate": "string",
      "lot": "string",
      "material": "string",
      "owner": "string",
      "packagedAmount": 1,
      "packaging": "string",
      "packagingGrossWeight": 1,
      "packagingNetWeight": 1,
      "project": "string",
      "serialNumbers": {},
      "totalGrossWeight": 1,
      "totalNetWeight": 1,
      "upc": {},
      "vendorLot": "string",
      "weightUom": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isFixedWeight` | boolean |  |
| `licensePlate` | string |  |
| `lot` | string |  |
| `material` | string |  |
| `owner` | string |  |
| `packagedAmount` | number |  |
| `packaging` | string |  |
| `packagingGrossWeight` | number |  |
| `packagingNetWeight` | number |  |
| `project` | string |  |
| `serialNumbers` | object |  |
| `totalGrossWeight` | number |  |
| `totalNetWeight` | number |  |
| `upc` | object |  |
| `vendorLot` | string |  |
| `weightUom` | string |  |

## Native endpoint

Through the native DateX (Legacy) API, this operation is `POST inventory/get` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inventory.md) for the provider-specific parameters and requirements.

