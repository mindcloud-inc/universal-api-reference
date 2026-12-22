# Voicemaker Universal API Examples

These examples use the MindCloud API key and Voicemaker connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List VoxFX Effects

Retrieves available VoxFX effects from Voicemaker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-vox-fx-effects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-vox-fx-effects/run', {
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
      "data": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [List VoxFX Effects action reference](actions/list-vox-fx-effects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voicemaker/latest/actions/list-vox-fx-effects).

## Convert Speech to Speech

Creates converted speech from uploaded audio in Voicemaker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/convert-speech-to-speech/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string",
    "voiceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/convert-speech-to-speech/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string",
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
      "path": "string",
      "remainChars": 1,
      "remainKeyChars": 1,
      "success": true,
      "usedChars": 1
    }
  ],
  "meta": {}
}
```

See the full [Convert Speech to Speech action reference](actions/convert-speech-to-speech.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voicemaker/latest/actions/convert-speech-to-speech).
