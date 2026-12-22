# Merit Universal API Examples

These examples use the MindCloud API key and Merit connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Taxes



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-taxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-taxes/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "countryCode": {},
      "countryId": 1,
      "id": "string",
      "name": "Ava Chen",
      "nameEN": "Ava Chen",
      "nameRU": "Ava Chen",
      "nonActive": true,
      "taxPct": 1
    }
  ],
  "meta": {}
}
```

See the full [List Taxes action reference](actions/list-taxes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/merit/latest/actions/list-taxes).

## Create Credit Invoice



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/create-credit-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "Customer": {},
    "DocDate": "string",
    "DueDate": "string",
    "InvoiceNo": "string",
    "InvoiceRow[]": [
      {}
    ],
    "TaxAmount[]": [
      {}
    ],
    "TotalAmount": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/create-credit-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "Customer": {},
      "DocDate": "string",
      "DueDate": "string",
      "InvoiceNo": "string",
      "InvoiceRow[]": [{}],
      "TaxAmount[]": [{}],
      "TotalAmount": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "CustomerId": "string",
      "InvoiceId": "string",
      "InvoiceNo": "string",
      "NewCustomer": "string",
      "RefNo": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Credit Invoice action reference](actions/create-credit-invoice.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/merit/latest/actions/create-credit-invoice).
