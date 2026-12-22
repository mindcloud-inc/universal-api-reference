# XPS Ship Universal API Examples

These examples use the MindCloud API key and XPS Ship connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Services

Retrieves shipping services from XPS Ship.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/list-services/run', {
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
      "carrierCode": "string",
      "carrierLabel": "string",
      "inbound": true,
      "packageTypes": [
        {}
      ],
      "serviceCode": "string",
      "serviceLabel": "string",
      "services": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Services action reference](actions/list-services.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/xPSShip/latest/actions/list-services).

## Assign Tags to Order

Assigns tags to an order in XPS Ship.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/assign-tags-to-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "integrationId": "string",
    "orderId": "string",
    "tagIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/assign-tags-to-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "integrationId": "string",
      "orderId": "string",
      "tagIds": "string"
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
      "ok": true
    }
  ],
  "meta": {}
}
```

See the full [Assign Tags to Order action reference](actions/assign-tags-to-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/xPSShip/latest/actions/assign-tags-to-order).
