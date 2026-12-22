# Atera Universal API Examples

These examples use the MindCloud API key and Atera connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get account info

Retrieves account details from Atera.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/get-account-info/run', {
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
      "accountID": "string",
      "companyName": "Ava Chen",
      "country": "string",
      "createdOn": "string",
      "isITDepartment": true,
      "plan": "string",
      "timeZoneName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get account info action reference](actions/get-account-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/atera/latest/actions/get-account-info).

## Add ticket comment

Creates a comment on a specific Atera ticket.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/add-ticket-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": 1,
    "commentText": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/add-ticket-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": 1,
      "commentText": "string"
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
      "ActionID": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add ticket comment action reference](actions/add-ticket-comment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/atera/latest/actions/add-ticket-comment).
