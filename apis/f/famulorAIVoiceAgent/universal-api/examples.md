# Famulor AI - Voice Agent Universal API Examples

These examples use the MindCloud API key and Famulor AI - Voice Agent connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Call

Retrieves call details from Famulor.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/get-call/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/get-call/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Call action reference](actions/get-call.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/famulorAIVoiceAgent/latest/actions/get-call).

## Create Assistant

Creates a new AI assistant in Famulor.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/create-assistant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language_id": 1,
    "name": "Ava Chen",
    "voice_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/create-assistant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language_id": 1,
      "name": "Ava Chen",
      "voice_id": 1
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
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Assistant action reference](actions/create-assistant.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/famulorAIVoiceAgent/latest/actions/create-assistant).
