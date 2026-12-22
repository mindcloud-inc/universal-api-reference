# Fidel API Universal API Examples

These examples use the MindCloud API key and Fidel API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Brands

Retrieves brands from Fidel API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/list-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/list-brands/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "accountId": "string",
      "consent": true,
      "created": "string",
      "id": "string",
      "live": true,
      "name": "Ava Chen",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Brands action reference](actions/list-brands.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fidelAPI/latest/actions/list-brands).

## Activate Offer on Card

Activates an offer on a Fidel card.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/activate-offer-on-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "offerId": "string",
    "cardId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/activate-offer-on-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "offerId": "string",
      "cardId": "string"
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
      "execution": 1,
      "resource": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Activate Offer on Card action reference](actions/activate-offer-on-card.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fidelAPI/latest/actions/activate-offer-on-card).
