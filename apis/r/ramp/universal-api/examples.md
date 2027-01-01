# Ramp Universal API Examples

These examples use the MindCloud API key and Ramp connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Vendors



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-vendors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-vendors/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [List Vendors action reference](actions/list-vendors.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ramp/latest/actions/list-vendors).

## Add Purchase Order Line Items



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/add-purchase-order-line-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderId": "string",
    "lineItems[]": [
      {}
    ],
    "lineItems[].unitPrice": "string",
    "lineItems[].unitQuantity": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/add-purchase-order-line-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderId": "string",
      "lineItems[]": [{}],
      "lineItems[].unitPrice": "string",
      "lineItems[].unitQuantity": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Purchase Order Line Items action reference](actions/add-purchase-order-line-items.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ramp/latest/actions/add-purchase-order-line-items).
