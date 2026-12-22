# Clockify: List Workspace Expenses

Lists all workspace expenses in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-workspace-expenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-workspace-expenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-workspace-expenses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dailyTotals": [
        [
          {}
        ]
      ],
      "expenses": {
        "count": 1,
        "expenses": [
          [
            {}
          ]
        ]
      },
      "weeklyTotals": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dailyTotals[]` | array<object> |  |
| `dailyTotals[].date` | string |  |
| `dailyTotals[].dateAsInstant` | date |  |
| `dailyTotals[].total` | number |  |
| `expenses` | object |  |
| `expenses.count` | number |  |
| `expenses.expenses[]` | array<object> |  |
| `expenses.expenses[].billable` | boolean |  |
| `expenses.expenses[].category` | object |  |
| `expenses.expenses[].category.archived` | boolean |  |
| `expenses.expenses[].category.hasUnitPrice` | boolean |  |
| `expenses.expenses[].category.id` | string |  |
| `expenses.expenses[].category.name` | string |  |
| `expenses.expenses[].category.priceInCents` | number |  |
| `expenses.expenses[].category.unit` | string |  |
| `expenses.expenses[].category.workspaceId` | string |  |
| `expenses.expenses[].date` | string |  |
| `expenses.expenses[].fileId` | string |  |
| `expenses.expenses[].fileName` | string |  |
| `expenses.expenses[].id` | string |  |
| `expenses.expenses[].isLocked` | boolean |  |
| `expenses.expenses[].locked` | boolean |  |
| `expenses.expenses[].notes` | string |  |
| `expenses.expenses[].project` | object |  |
| `expenses.expenses[].project.clientId` | string |  |
| `expenses.expenses[].project.clientName` | string |  |
| `expenses.expenses[].project.color` | string |  |
| `expenses.expenses[].project.id` | string |  |
| `expenses.expenses[].project.name` | string |  |
| `expenses.expenses[].quantity` | number |  |
| `expenses.expenses[].task` | object |  |
| `expenses.expenses[].task.id` | string |  |
| `expenses.expenses[].task.name` | string |  |
| `expenses.expenses[].total` | number |  |
| `expenses.expenses[].userId` | string |  |
| `expenses.expenses[].workspaceId` | string |  |
| `weeklyTotals[]` | array<object> |  |
| `weeklyTotals[].date` | string |  |
| `weeklyTotals[].total` | number |  |

## Native endpoint

Through the native Clockify API, this operation is `GET workspaces/:workspaceId/expenses` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-expenses.md) for the provider-specific parameters and requirements.

