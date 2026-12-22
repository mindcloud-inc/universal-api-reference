# DynamicPDF: Generate PDF From DLEX Layout

Generates a PDF from a DLEX layout in DynamicPDF API.

```
POST https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/generate-pdf-from-dlex-layout/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DynamicPDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/generate-pdf-from-dlex-layout/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "LayoutData": "string",
    "Resource": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/generate-pdf-from-dlex-layout/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "LayoutData": "string",
      "Resource": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `LayoutData` | file | yes | JSON layout data file for the DLEX report. |
| `Resource` | file | yes | DLEX resource file for the report layout. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | number | Generated PDF bytes returned by DynamicPDF. |
| `type` | string | Raw response wrapper type for the generated PDF content. |

## Native endpoint

Through the native DynamicPDF API, this operation is `POST /v1.0/dlex-layout` (base URL `https://api.dpdf.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-pdf-from-dlex-layout.md) for the provider-specific parameters and requirements.

