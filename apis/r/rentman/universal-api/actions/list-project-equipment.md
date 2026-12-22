# Rentman: List Project Equipment



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-project-equipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-project-equipment/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-project-equipment/run', {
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
| `id` | number | yes | Numeric Rentman project identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "custom": {},
      "delay_notified": true,
      "discount": 1,
      "displayname": "Ava Chen",
      "equipment": "string",
      "equipment_group": "string",
      "external_remark": "string",
      "factor": 1,
      "has_missings": true,
      "id": 1,
      "internal_remark": "string",
      "is_option": true,
      "ledger": "string",
      "ledger_debit": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "order": 1,
      "parent": "string",
      "planperiod_end": "2026-05-07T12:00:00.000Z",
      "planperiod_start": "2026-05-07T12:00:00.000Z",
      "quantity": 1,
      "quantity_total": 1,
      "serial_number_ids": "string",
      "subrent_reservations": 1,
      "unit_price": 1,
      "updateHash": "string",
      "warehouse_reservations": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `creator` | string |  |
| `custom` | object |  |
| `delay_notified` | boolean |  |
| `discount` | number |  |
| `displayname` | string |  |
| `equipment` | string |  |
| `equipment_group` | string |  |
| `external_remark` | string |  |
| `factor` | number |  |
| `has_missings` | boolean |  |
| `id` | number |  |
| `internal_remark` | string |  |
| `is_option` | boolean |  |
| `ledger` | string |  |
| `ledger_debit` | string |  |
| `modified` | date |  |
| `name` | string |  |
| `order` | number |  |
| `parent` | string |  |
| `planperiod_end` | date |  |
| `planperiod_start` | date |  |
| `quantity` | number |  |
| `quantity_total` | number |  |
| `serial_number_ids` | string |  |
| `subrent_reservations` | number |  |
| `unit_price` | number |  |
| `updateHash` | string |  |
| `warehouse_reservations` | number |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /projects/:id/projectequipment` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-equipment.md) for the provider-specific parameters and requirements.

