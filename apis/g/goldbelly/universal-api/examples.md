# Goldbelly Universal API Examples

These examples use the MindCloud API key and Goldbelly connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Products



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/list-products/run', {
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
      "inventory": 1,
      "name": "Ava Chen",
      "price": 1,
      "sku": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Products action reference](actions/list-products.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goldbelly/latest/actions/list-products).

## Bulk Update Orders



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/bulk-update-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orders[]": [
      {}
    ],
    "orders[].customerReferenceNumber": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/bulk-update-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orders[]": [{}],
      "orders[].customerReferenceNumber": 1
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
      "error": {
        "code": 1,
        "message": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Bulk Update Orders action reference](actions/bulk-update-orders.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goldbelly/latest/actions/bulk-update-orders).
