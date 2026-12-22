# PDF.co: Find Text in PDF

Finds text in a PDF in PDF.co.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/find-text-in-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/find-text-in-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://pdfco-test-files.s3.us-west-2.amazonaws.com/pdf-find/sample.pdf",
    "searchString": "invoice"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/find-text-in-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://pdfco-test-files.s3.us-west-2.amazonaws.com/pdf-find/sample.pdf",
      "searchString": "invoice"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Source PDF URL accessible by PDF.co. Example: `https://pdfco-test-files.s3.us-west-2.amazonaws.com/pdf-find/sample.pdf`. |
| `searchString` | string | yes | Text to search for in the PDF. Example: `invoice`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `async` | boolean | no | Set true to run as async job. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": [
        {}
      ],
      "credits": 1,
      "duration": 1,
      "error": true,
      "name": "Ava Chen",
      "pageCount": 1,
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
| `body` | array<object> |  |
| `credits` | number |  |
| `duration` | number |  |
| `error` | boolean |  |
| `name` | string |  |
| `pageCount` | number |  |
| `remainingCredits` | number |  |
| `status` | number |  |

## Native endpoint

Through the native PDF.co API, this operation is `POST /pdf/find` (base URL `https://api.pdf.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-text-in-pdf.md) for the provider-specific parameters and requirements.

