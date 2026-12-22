# QuickBooks Online: Get Transaction Detail by Account



```
POST https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-transaction-detail-by-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickBooks Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-transaction-detail-by-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickBooksOnline/actions/get-transaction-detail-by-account/run', {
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
| `start_date` | string | no | Start date for the report period. Use YYYY-MM-DD format. |
| `end_date` | string | no | End date for the report period. Use YYYY-MM-DD format. |
| `accounting_method` | list | no | Accounting basis to use for the report. One of: `0`, `1`. |
| `account` | string | no | QuickBooks account filter for the Transaction Detail by Account report. Use the QuickBooks account Id. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vendor` | string | no | Optional QuickBooks vendor filter for the account detail report. |
| `customer` | string | no | Optional QuickBooks customer filter for the account detail report. |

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
| `Rows` | object | Nested report rows, account sections, summaries, and transaction detail rows returned by QuickBooks. |

## Native endpoint

Through the native QuickBooks Online API, this operation is `GET /reports/TransactionDetailByAccount` (base URL `https://:quickbooksEnvironment/v3/company/:realmId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-detail-by-account.md) for the provider-specific parameters and requirements.

