# DateX (Legacy): List Materials



```
POST https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-materials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX (Legacy) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-materials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-materials/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | object | no |  |
| `filters.owner[]` | array<string> | no |  |
| `filters.project[]` | array<string> | no |  |
| `filters.status[]` | array<string> | no |  |
| `filters.lookup[]` | array<string> | no | An Array of lookup fields |
| `filters.globalMaterialName[]` | array<string> | no |  |
| `filters.materialName[]` | array<string> | no |  |
| `filters.materialGroup[]` | array<string> | no |  |
| `filters.materialId[]` | array<number> | no |  |
| `filters.upc[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "isFixedWeight": true,
      "isLotControlled": true,
      "isSerialControlled": true,
      "lookup": "string",
      "materialGroup": "string",
      "materialId": 1,
      "name": "Ava Chen",
      "owner": "string",
      "packagings": [
        {}
      ],
      "project": "string",
      "shelfLife": 1,
      "standardCost": 1,
      "standardPrice": 1,
      "status": "string",
      "storageCategory": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `isFixedWeight` | boolean |  |
| `isLotControlled` | boolean |  |
| `isSerialControlled` | boolean |  |
| `lookup` | string |  |
| `materialGroup` | string |  |
| `materialId` | number |  |
| `name` | string |  |
| `owner` | string |  |
| `packagings` | array<object> |  |
| `project` | string |  |
| `shelfLife` | number |  |
| `standardCost` | number |  |
| `standardPrice` | number |  |
| `status` | string |  |
| `storageCategory` | string |  |

## Native endpoint

Through the native DateX (Legacy) API, this operation is `POST materials/get` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-materials.md) for the provider-specific parameters and requirements.

