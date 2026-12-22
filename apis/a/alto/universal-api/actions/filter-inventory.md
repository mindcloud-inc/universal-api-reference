# Alto: Filter Inventory

Finds inventory items in Alto by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/filter-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/filter-inventory/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/filter-inventory/run', {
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
| `categoryType` | string | no | Inventory category type filter. |
| `inventoryStatus` | string | no | Inventory status filter. |
| `recordType` | string | no | Inventory record type filter. |
| `branchIds` | string | no | One or more Alto branch IDs to filter inventory results. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "branchId": "string",
      "instructionDate": "2026-05-07T12:00:00.000Z",
      "inventoryId": "string",
      "recordType": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `branchId` | string |  |
| `instructionDate` | date |  |
| `inventoryId` | string |  |
| `recordType` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Alto API, this operation is `GET /inventory/filter` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/filter-inventory.md) for the provider-specific parameters and requirements.

