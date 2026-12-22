# Rasayel Universal API Examples

These examples use the MindCloud API key and Rasayel connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get App

Retrieves the current Rasayel workspace details.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/get-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/get-app/run', {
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
      "companyDomain": "string",
      "createdAt": 1,
      "displayName": "Ava Chen",
      "id": 1,
      "updatedAt": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get App action reference](actions/get-app.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rasayel/latest/actions/get-app).

## Assign Conversation

Assigns a conversation to a user in Rasayel.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/assign-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/assign-conversation/run', {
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
      "clientMutationId": "string",
      "message": {}
    }
  ],
  "meta": {}
}
```

See the full [Assign Conversation action reference](actions/assign-conversation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rasayel/latest/actions/assign-conversation).
