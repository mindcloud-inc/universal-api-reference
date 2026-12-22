# TimeLive: List Expenses

Retrieves all expense records from TimeLive.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeLive/actions/list-expenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeLive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeLive/actions/list-expenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeLive/actions/list-expenses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "AccountExpenseId": 1,
      "AccountExpenseName": "Ava Chen",
      "AccountExpenseTypeId": 1,
      "DefaultExpenseRate": 1,
      "DisabledEditingOfRate": "string",
      "ExpenseType": "string",
      "IsBillable": "string",
      "IsDisabled": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AccountExpenseId` | number |  |
| `AccountExpenseName` | string |  |
| `AccountExpenseTypeId` | number |  |
| `DefaultExpenseRate` | number |  |
| `DisabledEditingOfRate` | string |  |
| `ExpenseType` | string |  |
| `IsBillable` | string |  |
| `IsDisabled` | string |  |

## Native endpoint

Through the native TimeLive API, this operation is `GET /Expenses` (base URL `https://mindcloudtl.livetecs.com/classic/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-expenses.md) for the provider-specific parameters and requirements.

