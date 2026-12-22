# Automatic Data Extraction: Extract Product With Custom Attributes From Browser HTML Only

Extracts product custom attributes from browser HTML only in Automatic Data Extraction.

```
POST https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-product-with-custom-attributes-from-browser-html-only/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Automatic Data Extraction `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-product-with-custom-attributes-from-browser-html-only/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customAttributes": {},
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-product-with-custom-attributes-from-browser-html-only/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customAttributes": {},
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customAttributes` | object | yes |  |
| `url` | string | yes | Absolute URL to extract data from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customAttributes": {},
      "product": {},
      "statusCode": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customAttributes` | object |  |
| `product` | object |  |
| `statusCode` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Automatic Data Extraction API, this operation is `POST /extract` (base URL `https://api.zyte.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-product-with-custom-attributes-from-browser-html-only.md) for the provider-specific parameters and requirements.

