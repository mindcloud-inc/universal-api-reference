# Cloud CLI Universal API Examples

These examples use the MindCloud API key and Cloud CLI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List AI Agent Models

Retrieves supported AI agent models from Cloud CLI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/list-ai-agent-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/list-ai-agent-models/run', {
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
      "defaultModel": "string",
      "options": [
        {
          "label": "string",
          "value": "string"
        }
      ],
      "provider": "string"
    }
  ],
  "meta": {}
}
```

See the full [List AI Agent Models action reference](actions/list-ai-agent-models.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudCLI/latest/actions/list-ai-agent-models).

## Create Environment

Creates a new environment in Cloud CLI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/create-environment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "My Backend API",
    "subdomain": "mybackend-abc123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/create-environment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "My Backend API",
      "subdomain": "mybackend-abc123"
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
      "accessUrl": "https://example.com",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "githubUrl": "https://example.com",
      "id": "string",
      "message": "string",
      "name": "Ava Chen",
      "status": "string",
      "subdomain": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Environment action reference](actions/create-environment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudCLI/latest/actions/create-environment).
