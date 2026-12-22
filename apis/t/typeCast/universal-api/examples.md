# TypeCast Universal API Examples

These examples use the MindCloud API key and TypeCast connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Subscription

Retrieves current subscription details from TypeCast.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/get-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/get-subscription/run', {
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
      "credits": {
        "planCredits": 1,
        "usedCredits": 1
      },
      "limits": {
        "concurrencyLimit": 1
      },
      "plan": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Subscription action reference](actions/get-subscription.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/typeCast/latest/actions/get-subscription).

## Streaming Text To Speech

Creates streaming speech audio in TypeCast.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/streaming-text-to-speech/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voiceId": "string",
    "text": "string",
    "model": "ssfm-v21"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeCast/actions/streaming-text-to-speech/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voiceId": "string",
      "text": "string",
      "model": "ssfm-v21"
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

See the full [Streaming Text To Speech action reference](actions/streaming-text-to-speech.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/typeCast/latest/actions/streaming-text-to-speech).
