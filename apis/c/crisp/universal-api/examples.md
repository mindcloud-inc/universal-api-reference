# Crisp Universal API Examples

These examples use the MindCloud API key and Crisp connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Plugin Account

Retrieves your plugin account from Crisp.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-plugin-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-plugin-account/run', {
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
      "pluginId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Plugin Account action reference](actions/get-plugin-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/crisp/latest/actions/get-plugin-account).

## Create New Conversation

Creates a new conversation in Crisp.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/create-new-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/create-new-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string"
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
      "sessionId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create New Conversation action reference](actions/create-new-conversation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/crisp/latest/actions/create-new-conversation).
