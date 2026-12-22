# BaseLinker Universal API Examples

These examples use the MindCloud API key and BaseLinker connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Order Sources

Retrieves order sources from BaseLinker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-order-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-order-sources/run', {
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

See the full [Get Order Sources action reference](actions/get-order-sources.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/baseLinker/latest/actions/get-order-sources).

## Add Order Product

Adds a product to an order in BaseLinker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/add-order-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "order_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/add-order-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "order_id": 1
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
      "orderProductId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Order Product action reference](actions/add-order-product.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/baseLinker/latest/actions/add-order-product).
