# Convertio: Upload Conversion File

Uploads a file for a conversion in Convertio.

```
POST https://connect.mindcloud.co/v2/universal/apps/convertio/actions/upload-conversion-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Convertio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertio/actions/upload-conversion-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filename": "Ava Chen",
    "id": "string",
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertio/actions/upload-conversion-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filename": "Ava Chen",
      "id": "string",
      "file": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filename` | string | yes | Input filename including extension. |
| `id` | string | yes | Conversion ID returned by Start Conversion. |
| `file` | file | yes | Binary file contents to upload for the conversion. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Convertio API, this operation is `PUT /convert/:id/:filename` (base URL `https://api.convertio.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-conversion-file.md) for the provider-specific parameters and requirements.

