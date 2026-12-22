# PDFMonkey: List PDF Engines

Retrieves PDF engines from PDFMonkey.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFMonkey/actions/list-pdf-engines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDFMonkey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFMonkey/actions/list-pdf-engines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFMonkey/actions/list-pdf-engines/run', {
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
      "pdfEngine": {
        "deprecatedOn": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "name": "Ava Chen",
        "version": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pdfEngine.deprecatedOn` | date | Deprecation date when present. |
| `pdfEngine.id` | string | PDF engine ID. |
| `pdfEngine.name` | string | PDF engine name. |
| `pdfEngine.version` | number | Engine version number. |

## Native endpoint

Through the native PDFMonkey API, this operation is `GET /pdf_engines` (base URL `https://api.pdfmonkey.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pdf-engines.md) for the provider-specific parameters and requirements.

