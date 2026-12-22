# Murf Core: List Voices

Retrieves available voices from Murf Core.

```
POST https://connect.mindcloud.co/v2/universal/apps/murfCore/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Murf Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | no | Optional Murf voice model filter. Valid values are FALCON or GEN2. |

## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accent` | string | Accent label returned by Murf. |
| `availableStyles` | array<string> | Available speaking styles for the voice. |
| `description` | string | Age-range description for the voice. |
| `displayLanguage` | string | Display language for the voice. |
| `displayName` | string | Human-readable voice name. |
| `gender` | string | Voice gender. |
| `locale` | string | Primary locale for the voice. |
| `supportedLocales` | object | Map of supported locales and their styles. |
| `voiceId` | string | Unique Murf voice identifier. |

## Native endpoint

Through the native Murf Core API, this operation is `GET /v1/speech/voices` (base URL `https://api.murf.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

