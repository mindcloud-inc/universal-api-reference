# Strale Universal API Examples

These examples use the MindCloud API key and Strale connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Wallet Balance

Retrieves your wallet balance from Strale.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-wallet-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-wallet-balance/run', {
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
      "balanceCents": 1,
      "currency": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Wallet Balance action reference](actions/get-wallet-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/strale/latest/actions/get-wallet-balance).

## Create Wallet Top-Up

Creates a wallet top-up checkout session in Strale.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/create-wallet-top-up/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "amount_cents": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strale/actions/create-wallet-top-up/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "amount_cents": 1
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
      "amountCents": 1,
      "checkoutUrl": "https://example.com",
      "sessionId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Wallet Top-Up action reference](actions/create-wallet-top-up.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/strale/latest/actions/create-wallet-top-up).
