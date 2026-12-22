# PDF.co: Parse Invoice with AI

Parses an invoice with AI in PDF.co.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/parse-invoice-with-ai/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/parse-invoice-with-ai/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/invoice.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/parse-invoice-with-ai/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/invoice.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of invoice PDF/image to parse. Example: `https://example.com/invoice.pdf`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits": 1,
      "duration": 1,
      "error": true,
      "jobId": "string",
      "remainingCredits": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | number |  |
| `duration` | number |  |
| `error` | boolean |  |
| `jobId` | string |  |
| `remainingCredits` | number |  |
| `status` | number |  |

## Native endpoint

Through the native PDF.co API, this operation is `POST /ai-invoice-parser` (base URL `https://api.pdf.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-invoice-with-ai.md) for the provider-specific parameters and requirements.

