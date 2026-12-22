# PDF API Hub: Extract Text From URL



```
POST https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF API Hub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileUrl": "https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileUrl": "https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileUrl` | string | yes | Public or signed PDF URL to download. Default: `https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf`. |
| `inline` | boolean | no | Return text inline instead of a file. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filename": "Ava Chen",
      "metadata": {},
      "pages": 1,
      "source": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filename` | string | Filename derived from the source PDF URL. |
| `metadata` | object | Provider metadata about the extraction output. |
| `pages` | number | Number of pages detected in the PDF. |
| `source` | string | Input source type used by the provider. |
| `text` | string | Extracted text content with page markers when inline text is returned. |

## Native endpoint

Through the native PDF API Hub API, this operation is `POST /extract-text-from-url` (base URL `https://api.prefillpdf.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-text-from-url.md) for the provider-specific parameters and requirements.

