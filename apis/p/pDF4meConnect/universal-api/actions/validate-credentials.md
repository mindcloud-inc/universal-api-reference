# PDF4me Connect: Validate Credentials



```
POST https://connect.mindcloud.co/v2/universal/apps/pDF4meConnect/actions/validate-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF4me Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDF4meConnect/actions/validate-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDF4meConnect/actions/validate-credentials/run', {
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
      "author": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "documentId": "string",
      "isEncrypted": true,
      "isLinearized": true,
      "isSigned": true,
      "keywords": "string",
      "modDate": "2026-05-07T12:00:00.000Z",
      "orientation": "string",
      "pageCount": 1,
      "pageHeightInMM": 1,
      "pageWidthInMM": 1,
      "pdfCompliance": "string",
      "pdfVersion": "string",
      "producer": "string",
      "size": 1,
      "subject": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `creationDate` | date |  |
| `creator` | string |  |
| `documentId` | string |  |
| `isEncrypted` | boolean |  |
| `isLinearized` | boolean |  |
| `isSigned` | boolean |  |
| `keywords` | string |  |
| `modDate` | date |  |
| `orientation` | string |  |
| `pageCount` | number |  |
| `pageHeightInMM` | number |  |
| `pageWidthInMM` | number |  |
| `pdfCompliance` | string |  |
| `pdfVersion` | string |  |
| `producer` | string |  |
| `size` | number |  |
| `subject` | string |  |
| `title` | string |  |

## Native endpoint

Through the native PDF4me Connect API, this operation is `POST /api/v2/GetPdfMetadata` (base URL `https://api.pdf4me.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-credentials.md) for the provider-specific parameters and requirements.

