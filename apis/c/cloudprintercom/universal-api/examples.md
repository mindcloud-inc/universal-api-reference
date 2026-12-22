# Cloudprinter.com Universal API Examples

These examples use the MindCloud API key and Cloudprinter.com connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Products

Retrieves products from Cloudprinter.com.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/list-products/run', {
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
      "availability": "string",
      "category": "string",
      "name": "Ava Chen",
      "note": "string",
      "reference": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Products action reference](actions/list-products.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudprintercom/latest/actions/list-products).

## Add Order

Creates an order in Cloudprinter.com.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/add-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reference": "string",
    "email": "ava@example.com",
    "addresses[]": [
      {}
    ],
    "addresses[].type": "delivery",
    "addresses[].firstname": "Ava",
    "addresses[].lastname": "Chen",
    "addresses[].street1": "string",
    "addresses[].zip": "string",
    "addresses[].city": "string",
    "addresses[].country": "string",
    "addresses[].email": "ava@example.com",
    "addresses[].phone": "string",
    "items[]": [
      {}
    ],
    "items[].reference": "string",
    "items[].product": "string",
    "items[].count": "string",
    "items[].files[]": [
      {}
    ],
    "items[].files[].type": "string",
    "items[].files[].url": "https://example.com",
    "items[].files[].md5sum": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/add-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reference": "string",
      "email": "ava@example.com",
      "addresses[]": [{}],
      "addresses[].type": "delivery",
      "addresses[].firstname": "Ava",
      "addresses[].lastname": "Chen",
      "addresses[].street1": "string",
      "addresses[].zip": "string",
      "addresses[].city": "string",
      "addresses[].country": "string",
      "addresses[].email": "ava@example.com",
      "addresses[].phone": "string",
      "items[]": [{}],
      "items[].reference": "string",
      "items[].product": "string",
      "items[].count": "string",
      "items[].files[]": [{}],
      "items[].files[].type": "string",
      "items[].files[].url": "https://example.com",
      "items[].files[].md5sum": "string"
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
      "order": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Order action reference](actions/add-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudprintercom/latest/actions/add-order).
