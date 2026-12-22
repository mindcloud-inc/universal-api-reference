# Winston AI: Check Plagiarism



```
POST https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/check-plagiarism/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Winston AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/check-plagiarism/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Paste at least 100 characters of text to scan"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/check-plagiarism/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Paste at least 100 characters of text to scan"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | The text to scan for plagiarism. Example: `Paste at least 100 characters of text to scan`. |
| `language` | string | no | Two-letter language code, or auto for auto-detection. Default: `auto`. Example: `auto`. |
| `country` | string | no | Country code to guide the scan context. Default: `us`. Example: `us`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | string | no | A public PDF, DOC, or DOCX URL to scan instead of raw text. Example: `https://example.com/file.pdf`. |
| `website` | string | no | A public website URL to scan instead of raw text. Example: `https://example.com/article`. |
| `excludedSources[]` | array<string> | no | Domains or URLs to exclude from the plagiarism score. Example: `example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attackDetected": {},
      "citations": [
        "string"
      ],
      "credits_remaining": 1,
      "credits_used": 1,
      "indexes": [
        {}
      ],
      "result": {},
      "scanInformation": {},
      "similarWords": [
        {}
      ],
      "sources": [
        {}
      ],
      "status": 1,
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attackDetected` | object | Indicators for zero-width-space and homoglyph attacks. |
| `citations` | array<string> | Detected citations in the provided text. |
| `credits_remaining` | number | Remaining Winston AI credits after the scan. |
| `credits_used` | number | Credits consumed by the scan. |
| `indexes` | array<object> | Plagiarism sequence ranges found in the input text. |
| `result` | object | Overall plagiarism scan summary metrics. |
| `scanInformation` | object | Metadata about the plagiarism scan request. |
| `similarWords` | array<object> | Similar words identified in the input text. |
| `sources` | array<object> | Matched sources found during the scan. |
| `status` | number | HTTP status code returned by Winston AI. |
| `text` | string | Input text used for the plagiarism scan. |

## Native endpoint

Through the native Winston AI API, this operation is `POST /v2/plagiarism` (base URL `https://api.gowinston.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-plagiarism.md) for the provider-specific parameters and requirements.

