# Wrangle Universal API Examples

These examples use the MindCloud API key and Wrangle connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Inboxes



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inboxes/run', {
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
      "inboxes": [
        {
          "createdAt": "string",
          "creatorId": "string",
          "defaultUserRole": "string",
          "description": {},
          "id": "string",
          "name": "Ava Chen",
          "status": "string",
          "updatedAt": "string",
          "userRoles": [
            {
              "role": "string",
              "userId": "string"
            }
          ]
        }
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Get Inboxes action reference](actions/get-inboxes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wrangle/latest/actions/get-inboxes).

## Create Ticket



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/create-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Quarterly access request",
    "inboxId": "inbox_uuid",
    "requesterId": "U12345678"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/create-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Quarterly access request",
      "inboxId": "inbox_uuid",
      "requesterId": "U12345678"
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
      "success": true,
      "ticket": {
        "assigneeId": {},
        "createdAt": "string",
        "creatorId": "string",
        "csatReason": {},
        "csatScore": {},
        "description": "string",
        "id": "string",
        "inboxId": "string",
        "name": "Ava Chen",
        "priority": "string",
        "requesterId": "string",
        "slackMessageChannel": "string",
        "slackMessageTs": "string",
        "slackOriginalMessage": {},
        "slackParentMessageTs": "string",
        "slackPermalinkUrl": "https://example.com",
        "status": "string",
        "updatedAt": "string",
        "workspaceId": "string",
        "workspaceTicketNumber": 1
      }
    }
  ],
  "meta": {}
}
```

See the full [Create Ticket action reference](actions/create-ticket.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wrangle/latest/actions/create-ticket).
