# Lunch Money Universal API Examples

These examples use the MindCloud API key and Lunch Money connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get current user



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-me/run', {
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
      "accountId": 1,
      "apiKeyLabel": "string",
      "budgetName": "Ava Chen",
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "primaryCurrency": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get current user action reference](actions/get-me.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lunchMoney/latest/actions/get-me).

## Attach a file to a transaction



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/attach-file-to-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transaction_id": 1,
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/attach-file-to-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transaction_id": 1,
      "file": "string"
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "notes": "string",
      "size": 1,
      "type": "string",
      "uploadedBy": 1
    }
  ],
  "meta": {}
}
```

See the full [Attach a file to a transaction action reference](actions/attach-file-to-transaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lunchMoney/latest/actions/attach-file-to-transaction).
