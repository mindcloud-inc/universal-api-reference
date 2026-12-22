# Rentman: List Equipment Serial Numbers



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-equipment-serial-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-equipment-serial-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-equipment-serial-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
| `id` | number | yes | Numeric Rentman equipment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "asset_location": "string",
      "book_value": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "current_book_value": 1,
      "custom": {},
      "depreciation_monthly": 1,
      "displayname": "Ava Chen",
      "equipment": "string",
      "id": 1,
      "image": "string",
      "last_subproject": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "next_inspection": "string",
      "purchase_costs": 1,
      "purchasedate": "string",
      "qrcodes": "string",
      "ref": "string",
      "remark": "string",
      "residual_value": 1,
      "sealed": true,
      "serial": "string",
      "tags": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `asset_location` | string |  |
| `book_value` | number |  |
| `created` | date |  |
| `creator` | string |  |
| `current_book_value` | number |  |
| `custom` | object |  |
| `depreciation_monthly` | number |  |
| `displayname` | string |  |
| `equipment` | string |  |
| `id` | number |  |
| `image` | string |  |
| `last_subproject` | string |  |
| `modified` | date |  |
| `next_inspection` | string |  |
| `purchase_costs` | number |  |
| `purchasedate` | string |  |
| `qrcodes` | string |  |
| `ref` | string |  |
| `remark` | string |  |
| `residual_value` | number |  |
| `sealed` | boolean |  |
| `serial` | string |  |
| `tags` | string |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /equipment/:id/serialnumbers` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-equipment-serial-numbers.md) for the provider-specific parameters and requirements.

