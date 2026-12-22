# Murf Core Universal API Examples

These examples use the MindCloud API key and Murf Core connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Voices

Retrieves available voices from Murf Core.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/murfCore/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/murfCore/actions/list-voices/run', {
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
      "accent": "string",
      "availableStyles": [
        "string"
      ],
      "description": "string",
      "displayLanguage": "string",
      "displayName": "Ava Chen",
      "gender": "string",
      "locale": "string",
      "supportedLocales": {},
      "voiceId": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Voices action reference](actions/list-voices.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/murfCore/latest/actions/list-voices).

## Synthesize Speech

Synthesizes speech from text in Murf Core.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/murfCore/actions/synthesize-speech/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "voiceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/murfCore/actions/synthesize-speech/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "voiceId": "string"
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
      "audioFile": "string",
      "audioLengthInSeconds": 1,
      "consumedCharacterCount": 1,
      "encodedAudio": "string",
      "remainingCharacterCount": 1,
      "warning": "string",
      "wordDurations": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Synthesize Speech action reference](actions/synthesize-speech.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/murfCore/latest/actions/synthesize-speech).
