# PDF API Hub: Extract Text From File



```
POST https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF API Hub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | PDF file upload; can also be a public PDF URL Default: `https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf`. |
| `inline` | boolean | no | Return text inline instead of file Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PDF API Hub API returns.

## Native endpoint

Through the native PDF API Hub API, this operation is `POST /extract-text` (base URL `https://api.prefillpdf.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-text-from-file.md) for the provider-specific parameters and requirements.

