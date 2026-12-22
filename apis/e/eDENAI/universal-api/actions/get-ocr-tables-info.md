# EDEN AI: Get OCR Tables Info

Retrieves feature information for OCR tables in EDEN AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/get-ocr-tables-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EDEN AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/get-ocr-tables-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/get-ocr-tables-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "endpoints": {
        "create": "string",
        "delete": "string",
        "get": "string",
        "list": "string"
      },
      "feature": "string",
      "inputSchema": {
        "fields": [
          {}
        ]
      },
      "mode": "string",
      "models": [
        {
          "model": "string",
          "regions": [
            {
              "code": "string",
              "name": "Ava Chen"
            }
          ]
        }
      ],
      "outputSchema": {
        "fields": [
          {}
        ]
      },
      "subfeature": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Subfeature description. |
| `endpoints` | object | Available endpoint operations for the subfeature. |
| `endpoints.create` | string | Create endpoint for submitting an async OCR tables job. |
| `endpoints.delete` | string | Endpoint for deleting an async OCR tables job. |
| `endpoints.get` | string | Endpoint for retrieving an async OCR tables job. |
| `endpoints.list` | string | Endpoint for listing async OCR tables jobs. |
| `feature` | string | Top-level Eden AI feature category. |
| `inputSchema` | object | Input schema for the OCR tables action. |
| `inputSchema.fields` | array<object> | Supported input fields. |
| `mode` | string | Execution mode for the subfeature. |
| `models` | array<object> | Provider models available for the subfeature. |
| `models[].model` | string | Provider model identifier. |
| `models[].regions` | array<object> | Regions supported by the model. |
| `models[].regions[].code` | string | Region code. |
| `models[].regions[].name` | string | Region name. |
| `outputSchema` | object | Output schema for OCR tables results. |
| `outputSchema.fields` | array<object> | Top-level output fields. |
| `subfeature` | string | Specific Eden AI subfeature key. |

## Native endpoint

Through the native EDEN AI API, this operation is `GET /info/ocr/ocr_tables_async` (base URL `https://api.edenai.run/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ocr-tables-info.md) for the provider-specific parameters and requirements.

