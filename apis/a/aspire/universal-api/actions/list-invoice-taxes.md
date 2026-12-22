# Aspire: List Invoice Taxes

Retrieves invoice taxes from your Aspire account.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-invoice-taxes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-invoice-taxes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-invoice-taxes/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Amount": 1,
      "InvoiceBatchID": 1,
      "InvoiceDate": "2026-05-07T12:00:00.000Z",
      "InvoiceID": 1,
      "InvoiceNumber": 1,
      "InvoiceTaxID": 1,
      "PaymentID": 1,
      "TaxEntityID": 1,
      "TaxEntityName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Amount` | number |  |
| `InvoiceBatchID` | number |  |
| `InvoiceDate` | date |  |
| `InvoiceID` | number |  |
| `InvoiceNumber` | number |  |
| `InvoiceTaxID` | number |  |
| `PaymentID` | number |  |
| `TaxEntityID` | number |  |
| `TaxEntityName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET InvoiceTaxes` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-invoice-taxes.md) for the provider-specific parameters and requirements.

