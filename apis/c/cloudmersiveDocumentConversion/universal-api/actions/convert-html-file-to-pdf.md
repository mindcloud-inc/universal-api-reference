# Cloudmersive Document Conversion: Convert HTML File to PDF

Converts an HTML file to PDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-html-file-to-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Document Conversion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-html-file-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inputFile": "PGgxPkNsb3VkbWVyc2l2ZSBEb2N1bWVudCBDb252ZXJzaW9uPC9oMT4="
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-html-file-to-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inputFile": "PGgxPkNsb3VkbWVyc2l2ZSBEb2N1bWVudCBDb252ZXJzaW9uPC9oMT4="
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inputFile` | file | yes | Input HTML document file to convert to PDF. Default: `PGgxPkNsb3VkbWVyc2l2ZSBEb2N1bWVudCBDb252ZXJzaW9uPC9oMT4=`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "outputFile": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `outputFile` | string | Converted PDF file content returned by Cloudmersive. |

## Native endpoint

Through the native Cloudmersive Document Conversion API, this operation is `POST /convert/html/to/pdf` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-html-file-to-pdf.md) for the provider-specific parameters and requirements.

