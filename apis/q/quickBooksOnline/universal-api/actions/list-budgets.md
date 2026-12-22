# QuickBooks Online: List Budgets



```
POST https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/list-budgets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickBooks Online `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/list-budgets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/list-budgets/run', {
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
      "Active": true,
      "BudgetDetail": [
        {}
      ],
      "BudgetEntryType": "string",
      "BudgetType": "string",
      "EndDate": "2026-05-07T12:00:00.000Z",
      "Id": "string",
      "Name": "Ava Chen",
      "StartDate": "2026-05-07T12:00:00.000Z",
      "SyncToken": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Active` | boolean | Whether the budget is active. |
| `BudgetDetail` | array<object> | Budget detail rows when returned by QuickBooks. |
| `BudgetEntryType` | string | Budget entry cadence, such as Monthly. |
| `BudgetType` | string | Budget type, such as ProfitAndLoss. |
| `EndDate` | date | Budget end date. |
| `Id` | string | QuickBooks budget ID. |
| `Name` | string | Budget name. |
| `StartDate` | date | Budget start date. |
| `SyncToken` | string | QuickBooks sync token for updates. |

## Native endpoint

Through the native QuickBooks Online API, this operation is `GET /query` (base URL `https://:quickbooksEnvironment/v3/company/:realmId`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-budgets.md) for the provider-specific parameters and requirements.

