# Merit: List Sales Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-sales-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Merit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-sales-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "PeriodStart": "20260401",
    "PeriodEnd": "20260430"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-sales-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "PeriodStart": "20260401",
      "PeriodEnd": "20260430"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `PeriodStart` | string | yes | Start date in YYYYmmdd from Merit docs. Example: `20260401`. |
| `PeriodEnd` | string | yes | End date in YYYYmmdd from Merit docs. Example: `20260430`. |
| `DateType` | number | no | 0=document date, 1=changed date. Default: `0`. |
| `UnPaid` | boolean | no | Filter unpaid invoices only. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ChangedDate": "2026-05-07T12:00:00.000Z",
      "CustomerId": "string",
      "CustomerName": "Ava Chen",
      "DocumentDate": "2026-05-07T12:00:00.000Z",
      "DueDate": "2026-05-07T12:00:00.000Z",
      "InvoiceNo": "string",
      "Paid": true,
      "SIHId": "string",
      "TotalSum": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ChangedDate` | date |  |
| `CustomerId` | string |  |
| `CustomerName` | string |  |
| `DocumentDate` | date |  |
| `DueDate` | date |  |
| `InvoiceNo` | string |  |
| `Paid` | boolean |  |
| `SIHId` | string |  |
| `TotalSum` | number |  |

## Native endpoint

Through the native Merit API, this operation is `POST v2/getinvoices` (base URL `https://aktiva.merit.ee/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales-invoices.md) for the provider-specific parameters and requirements.

