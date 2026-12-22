# Dachser Universal API Examples

These examples use the MindCloud API key and Dachser connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Stock

Retrieves stock records from Dachser by article or warehouse.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-stock/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-stock/run', {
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
      "articles": [
        {}
      ],
      "responseItems": [
        {}
      ],
      "storageCustomer": {},
      "warehouse": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Stock action reference](actions/get-stock.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dachser/latest/actions/get-stock).

## Create Labels

Creates shipping labels for a shipment in Dachser.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/create-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shipment": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dachser/actions/create-labels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shipment": {}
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
      "label": [
        "string"
      ],
      "relation": {},
      "ssccs": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Create Labels action reference](actions/create-labels.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dachser/latest/actions/create-labels).
