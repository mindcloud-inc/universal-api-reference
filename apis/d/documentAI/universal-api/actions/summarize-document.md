# Document AI: Summarize Document

Generates a one-paragraph summary of a document using Document AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/summarize-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/summarize-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "InputFile": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/summarize-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "InputFile": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `InputFile` | file | yes | Document file to summarize. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recognitionMode` | string | no | Optional recognition mode sent as a request header. Default: `Advanced`. |
| `language` | string | no | Optional three-letter ISO 639 language code sent as a request header. Default: `ENG`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentSummaryText": "string",
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentSummaryText` | string | Generated document summary. |
| `successful` | boolean | Whether summarization succeeded. |

## Native endpoint

Through the native Document AI API, this operation is `POST /document-ai/document/extract/summary` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/summarize-document.md) for the provider-specific parameters and requirements.

