# Aspire: List Inventory Locations

Retrieves inventory locations from your Aspire account.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-inventory-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-inventory-locations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-inventory-locations/run', {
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
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "addressID": 1,
      "addressLine1": "string",
      "addressLine2": {},
      "branchID": 1,
      "branchName": "Ava Chen",
      "city": "string",
      "defaultLocation": true,
      "inventoryLocationID": 1,
      "stateProvinceCode": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `addressID` | number |  |
| `addressLine1` | string |  |
| `addressLine2` | object |  |
| `branchID` | number |  |
| `branchName` | string |  |
| `city` | string |  |
| `defaultLocation` | boolean |  |
| `inventoryLocationID` | number |  |
| `stateProvinceCode` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET InventoryLocations` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inventory-locations.md) for the provider-specific parameters and requirements.

