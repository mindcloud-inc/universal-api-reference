# PayTabs Universal API Examples

These examples use the MindCloud API key and PayTabs connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Query Transaction by Reference



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/query-transaction-by-reference/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tran_ref": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/query-transaction-by-reference/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tran_ref": "string"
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
      "cartId": "string",
      "code": 1,
      "message": "string",
      "paymentResult": {},
      "profileId": 1,
      "trace": "string",
      "tranRef": "string"
    }
  ],
  "meta": {}
}
```

See the full [Query Transaction by Reference action reference](actions/query-transaction-by-reference.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/payTabs/latest/actions/query-transaction-by-reference).

## Cancel Invoice



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/cancel-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoice_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/cancel-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoice_id": "string"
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
      "code": 1,
      "invoiceId": "string",
      "invoiceStatus": "string",
      "message": "string",
      "trace": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel Invoice action reference](actions/cancel-invoice.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/payTabs/latest/actions/cancel-invoice).
