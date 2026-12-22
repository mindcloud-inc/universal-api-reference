# Fiscal Data Service: List Public Debt Interest Expense Records

Retrieves public debt interest expense records from Fiscal Data Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-public-debt-interest-expense-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiscal Data Service `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-public-debt-interest-expense-records/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-public-debt-interest-expense-records/run', {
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
      "expense_catg_desc": "string",
      "fytd_expense_amt": 1,
      "month_expense_amt": 1,
      "record_date": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expense_catg_desc` | string | Expense category description. |
| `fytd_expense_amt` | number | Fiscal year-to-date expense amount. |
| `month_expense_amt` | number | Monthly expense amount. |
| `record_date` | date | Record date. |

## Native endpoint

Through the native Fiscal Data Service API, this operation is `GET /v2/accounting/od/interest_expense` (base URL `https://api.fiscaldata.treasury.gov/services/api/fiscal_service`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-public-debt-interest-expense-records.md) for the provider-specific parameters and requirements.

