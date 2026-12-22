# Hub Planner: Get Event

Retrieves an event from Hub Planner.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hub Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/get-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/get-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Hub Planner event ID from the _id field. |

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

Through the native Hub Planner API, this operation is `GET /event/:id` (base URL `https://api.hubplanner.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

