# ConnectPay Universal API Examples

These examples use the MindCloud API key and ConnectPay connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Transactions

Retrieves bank account transactions from ConnectPay.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-account-transactions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-account-transactions/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Account Transactions action reference](actions/get-account-transactions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/connectPay/latest/actions/get-account-transactions).

## Activate Card

Activates a ChipAndPin card in ConnectPay.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/activate-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/activate-card/run', {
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

See the full [Activate Card action reference](actions/activate-card.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/connectPay/latest/actions/activate-card).
