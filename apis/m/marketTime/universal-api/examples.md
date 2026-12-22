# MarketTime Universal API Examples

These examples use the MindCloud API key and MarketTime connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Item Inventory



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/get-item-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/get-item-inventory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": 1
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

See the full [Get Item Inventory action reference](actions/get-item-inventory.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/marketTime/latest/actions/get-item-inventory).

## Update Item Inventory



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/update-item-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": "string",
    "itemNumber": "string",
    "manufacturerId": "string",
    "name": "Ava Chen",
    "unitPrice": 1,
    "unitQuantity": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/update-item-inventory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": "string",
      "itemNumber": "string",
      "manufacturerId": "string",
      "name": "Ava Chen",
      "unitPrice": 1,
      "unitQuantity": 1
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

See the full [Update Item Inventory action reference](actions/update-item-inventory.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/marketTime/latest/actions/update-item-inventory).
