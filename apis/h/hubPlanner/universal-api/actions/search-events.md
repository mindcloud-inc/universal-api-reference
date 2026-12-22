# Hub Planner: Search Events

Finds events in Hub Planner by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/search-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hub Planner `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/search-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/search-events/run', {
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
      "_id": "string",
      "backgroundColor": "string",
      "budgetCashAmount": 1,
      "budgetCurrency": "string",
      "budgetHours": 1,
      "createdDate": "2026-05-07T12:00:00.000Z",
      "eventCode": "string",
      "metadata": "string",
      "name": "Ava Chen",
      "note": "string",
      "resources": [
        "string"
      ],
      "status": "string",
      "updatedDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `backgroundColor` | string |  |
| `budgetCashAmount` | number |  |
| `budgetCurrency` | string |  |
| `budgetHours` | number |  |
| `createdDate` | date |  |
| `eventCode` | string |  |
| `metadata` | string |  |
| `name` | string |  |
| `note` | string |  |
| `resources` | array<string> |  |
| `status` | string |  |
| `updatedDate` | date |  |

## Native endpoint

Through the native Hub Planner API, this operation is `POST /event/search` (base URL `https://api.hubplanner.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-events.md) for the provider-specific parameters and requirements.

