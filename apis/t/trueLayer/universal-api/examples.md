# TrueLayer Universal API Examples

These examples use the MindCloud API key and TrueLayer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Merchant Accounts

Retrieves merchant accounts from TrueLayer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/list-merchant-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/list-merchant-accounts/run', {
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
      "account_identifiers": [
        {}
      ],
      "available_balance": 1,
      "currency": "string",
      "current_balance": 1,
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Merchant Accounts action reference](actions/list-merchant-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trueLayer/latest/actions/list-merchant-accounts).

## Cancel Payment

Cancels a payment in TrueLayer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/cancel-payment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/cancel-payment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "cancelled_at": "string",
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel Payment action reference](actions/cancel-payment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trueLayer/latest/actions/cancel-payment).
