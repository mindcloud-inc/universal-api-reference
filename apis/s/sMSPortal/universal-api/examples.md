# SMSPortal Universal API Examples

These examples use the MindCloud API key and SMSPortal connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Balance



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/retrieve-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/retrieve-balance/run', {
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
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Balance action reference](actions/retrieve-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sMSPortal/latest/actions/retrieve-balance).

## Send Messages



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/send-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messages[]": [
      {}
    ],
    "messages[].content": "string",
    "messages[].destination": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/send-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messages[]": [{}],
      "messages[].content": "string",
      "messages[].destination": "string"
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
      "sendResponse": {},
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

See the full [Send Messages action reference](actions/send-messages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sMSPortal/latest/actions/send-messages).
