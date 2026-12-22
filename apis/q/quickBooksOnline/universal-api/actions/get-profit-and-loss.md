# QuickBooks Online: Get Profit and Loss



```
POST https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-profit-and-loss/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickBooks Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-profit-and-loss/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-profit-and-loss/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start_date` | string | no | Start date for the report period. Use YYYY-MM-DD format. Example: `2026-01-01`. |
| `end_date` | string | no | End date for the report period. Use YYYY-MM-DD format. Example: `2026-03-31`. |
| `accounting_method` | list | no | Accounting basis to use for the report, such as Cash or Accrual. One of: `Accrual`, `Cash`. |
| `summarize_column_by` | list | no | Column grouping for the report, such as Total, Month, or Customers. One of: `Classes`, `Customers`, `Days`, `Departments`, `Month`, `Total`, `Vendors`, `Week`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customer` | string | no | Optional QuickBooks customer ID filter. |
| `vendor` | string | no | Optional QuickBooks vendor ID filter. |
| `class` | string | no | Optional QuickBooks class ID filter. |
| `department` | string | no | Optional QuickBooks department ID filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Columns": {},
      "Header": {},
      "Rows": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Columns` | object | Report column definitions returned by QuickBooks. |
| `Header` | object | Report metadata including report name, basis, period, currency, and options. |
| `Rows` | object | Nested report rows, sections, summaries, and data rows returned by QuickBooks. |

## Native endpoint

Through the native QuickBooks Online API, this operation is `GET /reports/ProfitAndLoss` (base URL `https://:quickbooksEnvironment/v3/company/:realmId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profit-and-loss.md) for the provider-specific parameters and requirements.

