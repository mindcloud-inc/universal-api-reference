# Dropbox Sign: Get Signature Request Files as File URL

Retrieves signature request files as file URLs from Dropbox Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-signature-request-files-as-file-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropbox Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-signature-request-files-as-file-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "signature_request_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-signature-request-files-as-file-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "signature_request_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `force_download` | number | no | Set to 0 to display the PDF in the browser instead of downloading it. |
| `signature_request_id` | string | yes | The ID of the Signature Request to retrieve files for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "fileUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expiresAt` | date |  |
| `fileUrl` | string |  |

## Native endpoint

Through the native Dropbox Sign API, this operation is `GET /signature_request/files_as_file_url/:signature_request_id` (base URL `https://api.hellosign.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signature-request-files-as-file-url.md) for the provider-specific parameters and requirements.

