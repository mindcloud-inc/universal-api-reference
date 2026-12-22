# SOS Inventory: List Lots



```
POST https://connect.mindcloud.co/v2/universal/apps/sOSInventory/actions/list-lots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SOS Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sOSInventory/actions/list-lots/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sOSInventory/actions/list-lots/run', {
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
| `query` | string | no | Match lot number, description, or item name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | list<string> | no | One of: `expired`, `notexpirednotrecalled`, `recalled`. |
| `archived` | list<string> | no | One of: `no`, `yes`. |
| `location` | list<string> | no | Calculate quantity totals for this location. |
| `createdSince` | date | no | Example: `2026-01-01T00:00:00`. |
| `updatedSince` | date | no | Example: `2026-01-01T00:00:00`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "available": 1,
      "description": "string",
      "expiration": "2026-05-07T12:00:00.000Z",
      "expired": true,
      "id": 1,
      "item": {
        "id": 1,
        "name": "Ava Chen"
      },
      "itemDescription": "string",
      "number": "string",
      "onhand": 1,
      "recalled": true,
      "starred": 1,
      "summaryOnly": true,
      "syncToken": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `available` | number |  |
| `description` | string |  |
| `expiration` | date |  |
| `expired` | boolean |  |
| `id` | number |  |
| `item.id` | number |  |
| `item.name` | string |  |
| `itemDescription` | string |  |
| `number` | string |  |
| `onhand` | number |  |
| `recalled` | boolean |  |
| `starred` | number |  |
| `summaryOnly` | boolean |  |
| `syncToken` | number |  |

## Native endpoint

Through the native SOS Inventory API, this operation is `GET /api/v2/lot` (base URL `https://api.sosinventory.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-lots.md) for the provider-specific parameters and requirements.

