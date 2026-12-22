# DateX: List Available Inventory



```
POST https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-available-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-available-inventory/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-available-inventory/run', {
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
| `warehouse` | string | yes | Warehouse lookup/name to query inventory availability for. |
| `filters.project` | string | yes | Project filter. Required by the DateX API. |
| `filters.owner` | string | no | Owner filter. |
| `filters.material` | string | no | Material filter. |
| `filters.upc` | string | no | UPC filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableBaseAmount": 1,
      "availablePackagedAmount": 1,
      "basePackaging": "string",
      "basePackagingAmount": 1,
      "inactiveBaseAmount": 1,
      "inactivePackagedAmount": 1,
      "material": "string",
      "owner": "string",
      "packaging": "string",
      "project": "string",
      "softAllocatedBaseAmount": 1,
      "softAllocatedPackagedAmount": 1,
      "totalBaseAmount": 1,
      "totalPackagedAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableBaseAmount` | number |  |
| `availablePackagedAmount` | number |  |
| `basePackaging` | string |  |
| `basePackagingAmount` | number |  |
| `inactiveBaseAmount` | number |  |
| `inactivePackagedAmount` | number |  |
| `material` | string |  |
| `owner` | string |  |
| `packaging` | string |  |
| `project` | string |  |
| `softAllocatedBaseAmount` | number |  |
| `softAllocatedPackagedAmount` | number |  |
| `totalBaseAmount` | number |  |
| `totalPackagedAmount` | number |  |

## Native endpoint

Through the native DateX API, this operation is `POST inventory_availability/get` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-available-inventory.md) for the provider-specific parameters and requirements.

