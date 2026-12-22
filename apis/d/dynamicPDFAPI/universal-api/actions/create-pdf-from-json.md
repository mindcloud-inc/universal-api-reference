# DynamicPDF: Create PDF From JSON

Creates a PDF from JSON in DynamicPDF API.

```
POST https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/create-pdf-from-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DynamicPDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/create-pdf-from-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "instructions": {
      "title": "MindCloud DynamicPDF API test",
      "author": "MindCloud",
      "inputs": [
        {
          "type": "page",
          "elements": [
            {
              "text": "MindCloud DynamicPDF API test",
              "type": "text",
              "placement": "topLeft"
            }
          ]
        }
      ],
      "creator": "DynamicPDF API"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/create-pdf-from-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "instructions": {"title":"MindCloud DynamicPDF API test","author":"MindCloud","inputs":[{"type":"page","elements":[{"text":"MindCloud DynamicPDF API test","type":"text","placement":"topLeft"}]}],"creator":"DynamicPDF API"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `instructions` | object | yes | DynamicPDF instructions document sent as raw JSON. Default: `{"title":"MindCloud DynamicPDF API test","author":"MindCloud","inputs":[{"type":"page","elements":[{"text":"MindCloud DynamicPDF API test","type":"text","placement":"topLeft"}]}],"creator":"DynamicPDF API"}`. |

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
| `data[]` | number |  |
| `type` | string |  |

## Native endpoint

Through the native DynamicPDF API, this operation is `POST /v1.0/pdf` (base URL `https://api.dpdf.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-pdf-from-json.md) for the provider-specific parameters and requirements.

