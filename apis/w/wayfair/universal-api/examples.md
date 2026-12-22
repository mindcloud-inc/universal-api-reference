# Wayfair Universal API Examples

These examples use the MindCloud API key and Wayfair connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Bill of Lading



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/get-bill-of-lading/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/get-bill-of-lading/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderNumber": "string"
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

See the full [Get Bill of Lading action reference](actions/get-bill-of-lading.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wayfair/latest/actions/get-bill-of-lading).

## Accept Order



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/accept-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/accept-order/run', {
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

See the full [Accept Order action reference](actions/accept-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wayfair/latest/actions/accept-order).
