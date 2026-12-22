# VoiceGenie Universal API Examples

These examples use the MindCloud API key and VoiceGenie connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Inbound Call Updates

Retrieves inbound call updates from VoiceGenie.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/get-inbound-call-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/get-inbound-call-updates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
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

See the full [Get Inbound Call Updates action reference](actions/get-inbound-call-updates.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voiceGenie/latest/actions/get-inbound-call-updates).

## Pause or Resume Campaign

Updates a campaign's running state in VoiceGenie.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/pause-or-resume-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string",
    "action": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/pause-or-resume-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string",
      "action": "string"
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
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Pause or Resume Campaign action reference](actions/pause-or-resume-campaign.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voiceGenie/latest/actions/pause-or-resume-campaign).
