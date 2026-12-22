# Megaventory Universal API Examples

These examples use the MindCloud API key and Megaventory connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Products

Retrieves existing product records from Megaventory.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/list-products/run', {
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
      "mvProducts": [
        {}
      ],
      "ResponseStatus": {}
    }
  ],
  "meta": {}
}
```

See the full [List Products action reference](actions/list-products.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/megaventory/latest/actions/list-products).

## Bulk Update Purchase Orders

Updates purchase orders in Megaventory in bulk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/bulk-update-purchase-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "PurchaseOrders": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/bulk-update-purchase-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "PurchaseOrders": {}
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
      "PurchaseOrdersResponses": [
        {}
      ],
      "ResponseStatus": {}
    }
  ],
  "meta": {}
}
```

See the full [Bulk Update Purchase Orders action reference](actions/bulk-update-purchase-orders.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/megaventory/latest/actions/bulk-update-purchase-orders).
