# Document AI: Summarize Document Advanced



```
POST https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/summarize-document-advanced/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/summarize-document-advanced/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/summarize-document-advanced/run', {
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
| `InputFile` | string | yes | Base64-encoded document content to summarize. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `RecognitionMode` | string | no | OCR recognition mode. Default: `Advanced`. |
| `Language` | string | no | Language code for summarization. Default: `ENG`. |
| `SummaryParagraphCount` | number | no | Number of paragraphs to include in the summary. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidenceScore": 1,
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
| `confidenceScore` | number | Summary confidence score. |
| `documentSummaryText` | string | Generated document summary. |
| `successful` | boolean | Whether advanced summarization succeeded. |

## Native endpoint

Through the native Document AI API, this operation is `POST /document-ai/document/extract/summary/advanced` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/summarize-document-advanced.md) for the provider-specific parameters and requirements.

