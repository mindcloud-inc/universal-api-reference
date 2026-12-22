# Prembly Universal API Examples

These examples use the MindCloud API key and Prembly connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Wallet Balance

Retrieves a wallet balance from Prembly.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-wallet-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-wallet-balance/run', {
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
      "balance": 1,
      "country_code": "string",
      "currency": "string",
      "email": "ava@example.com",
      "is_active": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Wallet Balance action reference](actions/get-wallet-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/prembly/latest/actions/get-wallet-balance).

## Account with Name Comparism

Creates account name comparism verification in Prembly.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/account-with-name-comparism/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prembly/actions/account-with-name-comparism/run', {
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
      "account_data": {
        "account_name": "Ava Chen",
        "account_number": "string",
        "bank_id": 1
      },
      "comparism_data": {
        "confidence": 1,
        "status": true
      },
      "detail": "string",
      "response_code": "string",
      "status": true,
      "verification": {
        "endpoint": "string",
        "reference": "string",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Account with Name Comparism action reference](actions/account-with-name-comparism.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/prembly/latest/actions/account-with-name-comparism).
