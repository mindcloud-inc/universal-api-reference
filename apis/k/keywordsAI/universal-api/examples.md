# Keywords AI Universal API Examples

These examples use the MindCloud API key and Keywords AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Health Check

Retrieves the current API health status from Keywords AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/health-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/health-check/run', {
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
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Health Check action reference](actions/health-check.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/keywordsAI/latest/actions/health-check).

## Create Chat Completion

Creates a chat completion in Keywords AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/create-chat-completion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/create-chat-completion/run', {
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
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Chat Completion action reference](actions/create-chat-completion.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/keywordsAI/latest/actions/create-chat-completion).
