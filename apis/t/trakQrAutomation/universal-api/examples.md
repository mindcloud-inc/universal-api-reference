# Trak Qr Automation Universal API Examples

These examples use the MindCloud API key and Trak Qr Automation connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Partner Balance

Retrieves partner balance from Trak Qr Automation.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trakQrAutomation/actions/get-partner-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trakQrAutomation/actions/get-partner-balance/run', {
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
      "attendeesCount": 1,
      "eventId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Partner Balance action reference](actions/get-partner-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trakQrAutomation/latest/actions/get-partner-balance).

## Create Attendee

Creates a new attendee for an event in Trak Qr Automation.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trakQrAutomation/actions/create-attendee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventKey": "string",
    "attachments[]": [
      {}
    ],
    "attachments[].kind": "string",
    "attachments[].val": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trakQrAutomation/actions/create-attendee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventKey": "string",
      "attachments[]": [{}],
      "attachments[].kind": "string",
      "attachments[].val": "string"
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
      "pdfUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Attendee action reference](actions/create-attendee.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trakQrAutomation/latest/actions/create-attendee).
