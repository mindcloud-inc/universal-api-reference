# VoiceShot Universal API Examples

These examples use the MindCloud API key and VoiceShot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Test Configuration

Retrieves a configuration test result from VoiceShot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/test-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/test-configuration/run', {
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
      "comment": "string",
      "errorId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Test Configuration action reference](actions/test-configuration.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voiceShot/latest/actions/test-configuration).

## Pause Pending Calls

Pauses pending calls in a VoiceShot campaign.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/pause-pending-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "menuId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/pause-pending-calls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "menuId": "string"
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
      "comment": "string",
      "errorId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Pause Pending Calls action reference](actions/pause-pending-calls.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voiceShot/latest/actions/pause-pending-calls).
