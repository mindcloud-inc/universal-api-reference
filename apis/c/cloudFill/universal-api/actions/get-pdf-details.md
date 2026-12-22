# CloudFill: Get PDF Details

Retrieves PDF metadata and field details from CloudFill.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudFill/actions/get-pdf-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudFill `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudFill/actions/get-pdf-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfKey": "pdf_abc123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudFill/actions/get-pdf-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfKey": "pdf_abc123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pdfKey` | string | yes | CloudFill PDF template key. Example: `pdf_abc123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fields": [
        {}
      ],
      "variables": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fields` | array<object> | Fields available in the PDF, including image fields. |
| `variables` | array<object> | Text variables that can be replaced during PDF generation. |

## Native endpoint

Through the native CloudFill API, this operation is `GET /api/meta/pdf/{pdfKey}` (base URL `https://api.cloudfill.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pdf-details.md) for the provider-specific parameters and requirements.

