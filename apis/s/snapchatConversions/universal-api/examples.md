# Snapchat Conversions Universal API Examples

These examples use the MindCloud API key and Snapchat Conversions connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get App Signal Readiness Scores

Retrieves app signal readiness scores in Snapchat Conversions.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/get-app-signal-readiness-scores/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "snapAppId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/get-app-signal-readiness-scores/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "snapAppId": "string"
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

See the full [Get App Signal Readiness Scores action reference](actions/get-app-signal-readiness-scores.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/snapchatConversions/latest/actions/get-app-signal-readiness-scores).

## Send Achievement Unlocked Event

Creates an achievement unlocked conversion event in Snapchat Conversions.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/send-achievement-unlocked-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/send-achievement-unlocked-event/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Send Achievement Unlocked Event action reference](actions/send-achievement-unlocked-event.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/snapchatConversions/latest/actions/send-achievement-unlocked-event).
