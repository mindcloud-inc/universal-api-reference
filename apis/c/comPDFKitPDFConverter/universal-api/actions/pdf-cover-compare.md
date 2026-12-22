# ComPDFKit PDF Converter: PDF Cover Compare

Creates a cover comparison for two PDFs.

```
POST https://connect.mindcloud.co/v2/universal/apps/comPDFKitPDFConverter/actions/pdf-cover-compare/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ComPDFKit PDF Converter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/comPDFKitPDFConverter/actions/pdf-cover-compare/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file1": "string",
    "file2": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/comPDFKitPDFConverter/actions/pdf-cover-compare/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file1": "string",
      "file2": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file1` | file | yes |  |
| `file2` | file | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "data": {},
      "msg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `data` | object |  |
| `msg` | string |  |

## Native endpoint

Through the native ComPDFKit PDF Converter API, this operation is `POST /v2/process/pdf/coverCompare` (base URL `https://api-server.compdf.com/server`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/pdf-cover-compare.md) for the provider-specific parameters and requirements.

