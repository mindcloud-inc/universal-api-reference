# DateX: List Materials



```
POST https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-materials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-materials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters.project[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-materials/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters.project[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters.project[]` | array<string> | yes | Project filters. Required by the DateX API. |
| `filters.owner[]` | array<string> | no | Owner filters. |
| `filters.lookup[]` | array<string> | no | Material lookup filters. |
| `filters.status[]` | array<string> | no | Material status filters. |
| `filters.globalMaterialName[]` | array<string> | no | Global material name filters. |
| `filters.materialName[]` | array<string> | no | Material name filters. |
| `filters.materialGroup[]` | array<string> | no | Material group filters. |
| `filters.materialId[]` | array<number> | no | Material ID filters. |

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

Through the native DateX API, this operation is `POST materials/get` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-materials.md) for the provider-specific parameters and requirements.

