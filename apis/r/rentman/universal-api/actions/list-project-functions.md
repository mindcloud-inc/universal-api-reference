# Rentman: List Project Functions



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-project-functions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-project-functions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-project-functions/run', {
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
      "amount": 1,
      "cost_rate": "string",
      "costs_variable": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "displayname": "Ava Chen",
      "duration": 1,
      "id": 1,
      "in_financial": true,
      "in_planning": true,
      "is_plannable": true,
      "ledger": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "price_rate": "string",
      "price_variable": 1,
      "project": "string",
      "subproject": "string",
      "taxclass": "string",
      "type": "string",
      "updateHash": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `cost_rate` | string |  |
| `costs_variable` | number |  |
| `created` | date |  |
| `creator` | string |  |
| `displayname` | string |  |
| `duration` | number |  |
| `id` | number |  |
| `in_financial` | boolean |  |
| `in_planning` | boolean |  |
| `is_plannable` | boolean |  |
| `ledger` | string |  |
| `modified` | date |  |
| `name` | string |  |
| `price_rate` | string |  |
| `price_variable` | number |  |
| `project` | string |  |
| `subproject` | string |  |
| `taxclass` | string |  |
| `type` | string |  |
| `updateHash` | string |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /projects/:id/projectfunctions` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-functions.md) for the provider-specific parameters and requirements.

