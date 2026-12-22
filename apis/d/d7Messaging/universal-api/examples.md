# D7 Messaging Universal API Examples

These examples use the MindCloud API key and D7 Messaging connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get SMS Pricing

Retrieves SMS pricing from D7 Messaging.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-sms-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-sms-pricing/run', {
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
      "AE": 1,
      "AU": 1,
      "BR": 1,
      "CA": 1,
      "DE": 1,
      "GB": 1,
      "IN": 1,
      "US": 1
    }
  ],
  "meta": {}
}
```

See the full [Get SMS Pricing action reference](actions/get-sms-pricing.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/d7Messaging/latest/actions/get-sms-pricing).

## Mark WhatsApp Message as Read

Marks a WhatsApp message as read in D7 Messaging.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/mark-whats-app-message-as-read/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/mark-whats-app-message-as-read/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "string"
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Mark WhatsApp Message as Read action reference](actions/mark-whats-app-message-as-read.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/d7Messaging/latest/actions/mark-whats-app-message-as-read).
