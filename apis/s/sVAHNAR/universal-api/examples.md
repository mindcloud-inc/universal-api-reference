# SVAHNAR Universal API Examples

These examples use the MindCloud API key and SVAHNAR connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Agent Configuration

Retrieves an agent configuration from SVAHNAR.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/get-agent-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/get-agent-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string"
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

See the full [Get Agent Configuration action reference](actions/get-agent-configuration.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sVAHNAR/latest/actions/get-agent-configuration).

## Run Agent

Runs an agent in SVAHNAR.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/run-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string",
    "message": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/run-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string",
      "message": "string"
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
      "additional_metadata": {},
      "request_metadata": {},
      "response": [
        {}
      ],
      "usage": {}
    }
  ],
  "meta": {}
}
```

See the full [Run Agent action reference](actions/run-agent.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sVAHNAR/latest/actions/run-agent).
