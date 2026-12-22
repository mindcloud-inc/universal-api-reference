# Giftbit Universal API Examples

These examples use the MindCloud API key and Giftbit connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Ping

Tests your Giftbit authentication and API health.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/ping/run', {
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
      "displayname": "Ava Chen",
      "info": {},
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Ping action reference](actions/ping.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/giftbit/latest/actions/ping).

## Create Campaign Order

Creates a Giftbit campaign order for emailed or shortlink rewards.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/create-campaign-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "priceInCents": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/create-campaign-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "priceInCents": 1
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
      "campaign": {},
      "info": {},
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Campaign Order action reference](actions/create-campaign-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/giftbit/latest/actions/create-campaign-order).
