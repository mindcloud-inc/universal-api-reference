# Nutrient - Watermark to PDF: Add Page Range Watermark to PDF

Updates selected PDF pages with a watermark in Nutrient.

```
POST https://connect.mindcloud.co/v2/universal/apps/nutrientWatermarkToPDF/actions/add-page-range-watermark-to-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nutrient - Watermark to PDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientWatermarkToPDF/actions/add-page-range-watermark-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "document": "string",
    "instructions": {
      "parts": [
        {
          "file": "document",
          "pages": {
            "end": 0,
            "start": 0
          },
          "actions": [
            {
              "left": 0,
              "text": "Confidential",
              "type": "watermark",
              "width": 250,
              "bottom": "100%",
              "height": 100,
              "opacity": 0.4,
              "fontSize": 36,
              "fontColor": "#FF0000",
              "fontFamily": "Helvetica"
            }
          ]
        }
      ]
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientWatermarkToPDF/actions/add-page-range-watermark-to-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "document": "string",
      "instructions": {"parts":[{"file":"document","pages":{"end":0,"start":0},"actions":[{"left":0,"text":"Confidential","type":"watermark","width":250,"bottom":"100%","height":100,"opacity":0.4,"fontSize":36,"fontColor":"#FF0000","fontFamily":"Helvetica"}]}]}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `document` | file | yes | PDF file to watermark. |
| `instructions` | object | yes | Build instructions with a page selection. Adjust pages.start and pages.end to choose the target range. Default: `{"parts":[{"file":"document","pages":{"end":0,"start":0},"actions":[{"left":0,"text":"Confidential","type":"watermark","width":250,"bottom":"100%","height":100,"opacity":0.4,"fontSize":36,"fontColor":"#FF0000","fontFamily":"Helvetica"}]}]}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "resultPdf": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `resultPdf` | string | Processed PDF returned by Nutrient. |

## Native endpoint

Through the native Nutrient - Watermark to PDF API, this operation is `POST /build` (base URL `https://api.nutrient.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-page-range-watermark-to-pdf.md) for the provider-specific parameters and requirements.

