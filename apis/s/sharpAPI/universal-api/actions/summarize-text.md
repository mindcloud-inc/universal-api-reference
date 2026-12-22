# SharpAPI: Summarize Text

Creates a text summary job in SharpAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/summarize-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SharpAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/summarize-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "Paste the text you want summarized."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/summarize-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "Paste the text you want summarized."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Content to summarize. Example: `Paste the text you want summarized.`. |
| `voiceTone` | string | no | Preferred tone of the summary. Example: `Professional`. |
| `maxLength` | number | no | Suggested maximum summary length in words. Example: `100`. |
| `language` | string | no | Language for the summarized output. Default: `English`. Example: `English`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `context` | string | no | Additional processing instructions for the summary. Example: `Focus on the operational benefits.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "job_id": "string",
      "status_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `job_id` | string | SharpAPI job identifier. |
| `status_url` | string | Job status URL returned by SharpAPI. |

## Native endpoint

Through the native SharpAPI API, this operation is `POST /content/summarize` (base URL `https://sharpapi.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/summarize-text.md) for the provider-specific parameters and requirements.

