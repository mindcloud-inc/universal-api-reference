# Hamsa Universal API Examples

These examples use the MindCloud API key and Hamsa connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Project By API Key

Retrieves a project from Hamsa by API key.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-project-by-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-project-by-api-key/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isDeactivated": true,
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Get Project By API Key action reference](actions/get-project-by-api-key.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hamsa/latest/actions/get-project-by-api-key).

## Assign Phone Number to Voice Agent

Assigns a phone number to a Hamsa voice agent.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/assign-phone-number-to-voice-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "string",
    "voiceAgentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/assign-phone-number-to-voice-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumber": "string",
      "voiceAgentId": "string"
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "label": "string",
      "number": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": "string",
      "voiceAgentId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Assign Phone Number to Voice Agent action reference](actions/assign-phone-number-to-voice-agent.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hamsa/latest/actions/assign-phone-number-to-voice-agent).
