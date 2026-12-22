# LLMLayer: Extract PDF Content

Retrieves extracted text from a PDF in LLMLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/extract-pdf-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/extract-pdf-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/document.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/extract-pdf-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/document.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | PDF URL to process. Example: `https://example.com/document.pdf`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cost": 1,
      "pages": 1,
      "statusCode": 1,
      "text": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cost` | number | LLMLayer request cost. |
| `pages` | number | Number of pages processed. |
| `statusCode` | number | HTTP status code returned by the PDF fetch. |
| `text` | string | Extracted PDF text. |
| `url` | string | Processed PDF URL. |

## Native endpoint

Through the native LLMLayer API, this operation is `POST /api/v2/get_pdf_content` (base URL `https://api.llmlayer.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-pdf-content.md) for the provider-specific parameters and requirements.

