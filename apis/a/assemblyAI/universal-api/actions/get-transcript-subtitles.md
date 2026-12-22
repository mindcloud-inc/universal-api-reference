# AssemblyAI: Get Transcript Subtitles

Retrieves subtitle text for an AssemblyAI transcript.

```
POST https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/get-transcript-subtitles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AssemblyAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/get-transcript-subtitles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transcriptId": "string",
    "subtitleFormat": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/get-transcript-subtitles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transcriptId": "string",
      "subtitleFormat": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transcriptId` | string | yes | The transcript ID to export subtitles for. |
| `subtitleFormat` | string | yes | Subtitle format to export. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `charsPerCaption` | number | no | Maximum characters per subtitle caption. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Subtitle text payload returned by AssemblyAI. |

## Native endpoint

Through the native AssemblyAI API, this operation is `GET /v2/transcript/:transcript_id/:subtitle_format` (base URL `https://api.assemblyai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transcript-subtitles.md) for the provider-specific parameters and requirements.

