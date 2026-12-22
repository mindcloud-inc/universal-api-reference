# TimelinesAI Universal API Examples

These examples use the MindCloud API key and TimelinesAI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List WhatsApp Accounts

Retrieves WhatsApp accounts connected in TimelinesAI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/list-whatsapp-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/list-whatsapp-accounts/run', {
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
      "data": {
        "whatsappAccounts": [
          {
            "accountName": "Ava Chen",
            "connectedOn": "string",
            "id": "string",
            "ownerEmail": "ava@example.com",
            "ownerName": "Ava Chen",
            "phone": "string",
            "status": "string"
          }
        ]
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [List WhatsApp Accounts action reference](actions/list-whatsapp-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/timelinesAI/latest/actions/list-whatsapp-accounts).

## Add Chat Labels

Adds labels to a specific TimelinesAI chat.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/add-chat-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": 1,
    "labels[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/add-chat-labels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": 1,
      "labels[]": ["string"]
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
      "data": {
        "labels": [
          "string"
        ]
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Chat Labels action reference](actions/add-chat-labels.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/timelinesAI/latest/actions/add-chat-labels).
