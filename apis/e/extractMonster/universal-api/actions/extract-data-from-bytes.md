# Extract Monster: Extract Data From Bytes

Extracts structured data from file bytes in Extract Monster.

```
POST https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/extract-data-from-bytes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extract Monster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/extract-data-from-bytes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileBytes": "Paste base64-encoded file content.",
    "filename": "example.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/extract-data-from-bytes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileBytes": "Paste base64-encoded file content.",
      "filename": "example.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileBytes` | string | yes | Base64-encoded file content. Example: `Paste base64-encoded file content.`. |
| `filename` | string | yes | Original filename with extension. Example: `example.pdf`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extractedData": {},
      "filename": "Ava Chen",
      "fileSize": 1,
      "fileType": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extractedData` | object | Structured extraction payload returned for the byte input. |
| `filename` | string | Submitted file name. |
| `fileSize` | number | Decoded input size in bytes. |
| `fileType` | string | Detected file/media type. |
| `status` | string | Extraction request status. |

## Native endpoint

Through the native Extract Monster API, this operation is `POST /v1/extract/bytes` (base URL `https://api.extract.monster`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-data-from-bytes.md) for the provider-specific parameters and requirements.

