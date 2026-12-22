# eSign Genie Universal API Examples

These examples use the MindCloud API key and eSign Genie connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List All Users

Retrieves users from eSign Genie.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/list-users/run', {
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
      "allActiveUsers": 1,
      "allInactiveUsers": 1,
      "usersList": [
        {
          "active": true,
          "emailId": "ava@example.com",
          "firstName": "Ava",
          "lastName": "Chen",
          "partyId": 1,
          "userRole": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List All Users action reference](actions/list-users.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eSignGenie/latest/actions/list-users).

## Cancel Envelope

Cancels an envelope in eSign Genie.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/cancel-envelope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/cancel-envelope/run', {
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

See the full [Cancel Envelope action reference](actions/cancel-envelope.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eSignGenie/latest/actions/cancel-envelope).
