# Nutrient - PDF OCR: OCR Document

Retrieves a searchable PDF from Nutrient using OCR.

```
POST https://connect.mindcloud.co/v2/universal/apps/nutrientPDFOCR/actions/ocr-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nutrient - PDF OCR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientPDFOCR/actions/ocr-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "Upload a scanned PDF or image file",
    "data.language": "english"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientPDFOCR/actions/ocr-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "Upload a scanned PDF or image file",
      "data.language": "english"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | Image or scanned document to run OCR on. Example: `Upload a scanned PDF or image file`. |
| `data.language` | string | yes | OCR language to use. Nutrient's example uses english. Default: `english`. Example: `english`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pdf": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pdf` | string | Base64-encoded searchable PDF returned by the OCR endpoint when captured as a raw response. |

## Native endpoint

Through the native Nutrient - PDF OCR API, this operation is `POST /processor/ocr` (base URL `https://api.nutrient.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ocr-document.md) for the provider-specific parameters and requirements.

