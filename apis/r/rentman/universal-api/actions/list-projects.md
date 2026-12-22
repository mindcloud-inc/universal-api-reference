# Rentman: List Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-projects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-projects/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "account_manager": "string",
      "already_invoiced": 1,
      "color": "string",
      "conditions": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "current": 1,
      "cust_contact": "string",
      "custom": {},
      "customer": "string",
      "deposit_status": "string",
      "displayname": "Ava Chen",
      "equipment_period_from": "2026-05-07T12:00:00.000Z",
      "equipment_period_to": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "loc_contact": "string",
      "location": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "number": 1,
      "planperiod_end": "2026-05-07T12:00:00.000Z",
      "planperiod_start": "2026-05-07T12:00:00.000Z",
      "power": 1,
      "project_type": "string",
      "purchasecosts": 1,
      "reference": "string",
      "refundabledeposit": 1,
      "tags": "string",
      "updateHash": "string",
      "usageperiod_end": "2026-05-07T12:00:00.000Z",
      "usageperiod_start": "2026-05-07T12:00:00.000Z",
      "volume": 1,
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_manager` | string |  |
| `already_invoiced` | number |  |
| `color` | string |  |
| `conditions` | string |  |
| `created` | date |  |
| `creator` | string |  |
| `current` | number |  |
| `cust_contact` | string |  |
| `custom` | object |  |
| `customer` | string |  |
| `deposit_status` | string |  |
| `displayname` | string |  |
| `equipment_period_from` | date |  |
| `equipment_period_to` | date |  |
| `id` | number |  |
| `loc_contact` | string |  |
| `location` | string |  |
| `modified` | date |  |
| `name` | string |  |
| `number` | number |  |
| `planperiod_end` | date |  |
| `planperiod_start` | date |  |
| `power` | number |  |
| `project_type` | string |  |
| `purchasecosts` | number |  |
| `reference` | string |  |
| `refundabledeposit` | number |  |
| `tags` | string |  |
| `updateHash` | string |  |
| `usageperiod_end` | date |  |
| `usageperiod_start` | date |  |
| `volume` | number |  |
| `weight` | number |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /projects` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

