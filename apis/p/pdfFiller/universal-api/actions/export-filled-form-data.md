# PdfFiller: Export Filled Form Data

Retrieves exported data for a filled form in PdfFiller.

```
POST https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/export-filled-form-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PdfFiller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/export-filled-form-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkToFillId": "https://example.com",
    "filledFormId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/export-filled-form-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkToFillId": "https://example.com",
      "filledFormId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkToFillId` | string | yes |  |
| `filledFormId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "pages": [
        {
          "fillable_fields_num": 1,
          "fillable_fields": [
            {
              "content": "string",
              "name": "Ava Chen"
            }
          ],
          "integer": 1,
          "prefilled_content_num": 1
        }
      ],
      "status": "string",
      "time": "string",
      "total_pages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `pages[].fillable_fields_num` | number |  |
| `pages[].fillable_fields[].content` | string |  |
| `pages[].fillable_fields[].name` | string |  |
| `pages[].integer` | number |  |
| `pages[].prefilled_content_num` | number |  |
| `status` | string |  |
| `time` | string |  |
| `total_pages` | number |  |

## Native endpoint

Through the native PdfFiller API, this operation is `GET /v2/fillable_forms/:linkToFillId/filled_forms/:filledFormId/export` (base URL `https://api.pdffiller.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-filled-form-data.md) for the provider-specific parameters and requirements.

