# Datalyse Universal API Examples

These examples use the MindCloud API key and Datalyse connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get All Agents

Retrieves all company agents from Datalyse.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/get-all-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/get-all-agents/run', {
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
      "agentId": "string",
      "avatar": "string",
      "email": "ava@example.com",
      "language": "string",
      "lastname": "Chen",
      "name": "Ava Chen",
      "phone": "string",
      "role": "string",
      "status": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get All Agents action reference](actions/get-all-agents.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/datalyse/latest/actions/get-all-agents).

## Add Note To Company

Adds a note to a company in Datalyse.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/add-note-to-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyLeadId": "string",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/add-note-to-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyLeadId": "string",
      "text": "string"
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
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Note To Company action reference](actions/add-note-to-company.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/datalyse/latest/actions/add-note-to-company).
