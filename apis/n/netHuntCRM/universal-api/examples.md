# NetHunt CRM Universal API Examples

These examples use the MindCloud API key and NetHunt CRM connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify Request Credentials

Verifies request credentials for NetHunt CRM.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netHuntCRM/actions/verify-request-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netHuntCRM/actions/verify-request-credentials/run', {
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
      "user": {}
    }
  ],
  "meta": {}
}
```

See the full [Verify Request Credentials action reference](actions/verify-request-credentials.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/netHuntCRM/latest/actions/verify-request-credentials).

## Add Gmail Thread to Record

Adds a Gmail thread to a NetHunt CRM record.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netHuntCRM/actions/add-gmail-thread-to-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gmailThreadId": "string",
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netHuntCRM/actions/add-gmail-thread-to-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gmailThreadId": "string",
      "recordId": "string"
    }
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

See the full [Add Gmail Thread to Record action reference](actions/add-gmail-thread-to-record.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/netHuntCRM/latest/actions/add-gmail-thread-to-record).
