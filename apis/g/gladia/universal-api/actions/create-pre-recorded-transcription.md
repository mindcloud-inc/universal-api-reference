# Gladia: Create Pre-recorded Transcription

Creates a pre-recorded transcription job in Gladia.

```
POST https://connect.mindcloud.co/v2/universal/apps/gladia/actions/create-pre-recorded-transcription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gladia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gladia/actions/create-pre-recorded-transcription/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gladia/actions/create-pre-recorded-transcription/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `audioUrl` | string | yes | Publicly accessible audio URL for the new pre-recorded transcription job. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "resultUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `resultUrl` | string |  |

## Native endpoint

Through the native Gladia API, this operation is `POST /v2/pre-recorded` (base URL `https://api.gladia.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-pre-recorded-transcription.md) for the provider-specific parameters and requirements.

