# LMNT Universal API Examples

These examples use the MindCloud API key and LMNT connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Account Info

Retrieves your account details from LMNT.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/account-info/run', {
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
      "plan": {
        "character_limit": 1,
        "commercial_use_allowed": true,
        "professional_voice_limit": 1,
        "type": "string"
      },
      "usage": {
        "characters": 1,
        "credit_characters": 1,
        "instant_voices": 1,
        "period_end": 1,
        "professional_voices": 1
      }
    }
  ],
  "meta": {}
}
```

See the full [Account Info action reference](actions/account-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lMNT/latest/actions/account-info).

## Create Voice

Creates a new voice in LMNT.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/create-voice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "enhance": true,
    "files": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lMNT/actions/create-voice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "enhance": true,
      "files": "string",
      "name": "Ava Chen"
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
      "gender": "string",
      "id": "string",
      "name": "Ava Chen",
      "owner": "string",
      "preview_url": "https://example.com",
      "starred": true,
      "state": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Voice action reference](actions/create-voice.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lMNT/latest/actions/create-voice).
