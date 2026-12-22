# Gladia Universal API Examples

These examples use the MindCloud API key and Gladia connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Pre-recorded Transcriptions

Retrieves pre-recorded transcription jobs from Gladia.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gladia/actions/list-pre-recorded-transcriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gladia/actions/list-pre-recorded-transcriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "current": "string",
      "first": "string",
      "items": [
        {}
      ],
      "next": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Pre-recorded Transcriptions action reference](actions/list-pre-recorded-transcriptions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gladia/latest/actions/list-pre-recorded-transcriptions).

## Create Legacy Audio Transcription

Creates a legacy audio transcription job in Gladia.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gladia/actions/create-legacy-audio-transcription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "audioUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gladia/actions/create-legacy-audio-transcription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "audioUrl": "https://example.com"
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
      "prediction": [
        {}
      ],
      "predictionRaw": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Legacy Audio Transcription action reference](actions/create-legacy-audio-transcription.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gladia/latest/actions/create-legacy-audio-transcription).
