# PocketSmith: Get Budget Summary For User

Retrieves a budget summary for a PocketSmith user.

```
POST https://connect.mindcloud.co/v2/universal/apps/pocketSmith/actions/get-budget-summary-for-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PocketSmith `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pocketSmith/actions/get-budget-summary-for-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "string",
    "interval": 1,
    "period": "string",
    "startDate": "string",
    "userId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pocketSmith/actions/get-budget-summary-for-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "string",
      "interval": 1,
      "period": "string",
      "startDate": "string",
      "userId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | yes | The date to stop analysing the budget from. |
| `interval` | number | yes | The period interval to analyse in. |
| `period` | string | yes | The period to analyse in. |
| `startDate` | string | yes | The date to start analysing the budget from. |
| `userId` | number | yes | The unique identifier of the PocketSmith user. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PocketSmith API returns.

## Native endpoint

Through the native PocketSmith API, this operation is `GET /users/:id/budget_summary` (base URL `https://api.pocketsmith.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-budget-summary-for-user.md) for the provider-specific parameters and requirements.

