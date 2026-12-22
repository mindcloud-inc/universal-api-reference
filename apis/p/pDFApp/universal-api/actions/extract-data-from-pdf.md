# PDF-app: Extract Data From PDF

Retrieves extracted data from a PDF in PDF-app.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/extract-data-from-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF-app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/extract-data-from-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/extract-data-from-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileUrl` | string | yes | Public URL of the PDF file to extract data from. |
| `templateId` | string | no | Optional extraction template ID. |
| `async` | boolean | no | Run the extraction asynchronously and fetch the result later by job ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content[].name` | string | no | Label for one extraction region. |
| `content[].rectangle` | string | no | Rectangle coordinates for one extraction region, for example {65, 69, 196, 21}. |
| `content[].page` | number | no | Page number for one extraction region. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsConsumed": 1,
      "creditsRemaining": 1,
      "extraction_results": [
        "string"
      ],
      "job_id": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsConsumed` | number |  |
| `creditsRemaining` | number |  |
| `extraction_results` | array |  |
| `job_id` | string |  |
| `message` | string |  |

## Native endpoint

Through the native PDF-app API, this operation is `POST /extract_pdf_to_data_py` (base URL `https://api.pdf-app.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-data-from-pdf.md) for the provider-specific parameters and requirements.

