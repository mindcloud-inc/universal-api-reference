# Hyperzod Universal API Examples

These examples use the MindCloud API key and Hyperzod connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Order Status

Retrieves available order statuses from Hyperzod.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperzod/actions/list-order-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperzod/actions/list-order-status/run', {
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [List Order Status action reference](actions/list-order-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hyperzod/latest/actions/list-order-status).

## Bulk Update Product Inventory

Updates product inventory counts in bulk in Hyperzod.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperzod/actions/bulk-update-product-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperzod/actions/bulk-update-product-inventory/run', {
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Bulk Update Product Inventory action reference](actions/bulk-update-product-inventory.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hyperzod/latest/actions/bulk-update-product-inventory).
