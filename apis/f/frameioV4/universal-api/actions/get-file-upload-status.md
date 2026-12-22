# Frame.io v4: Get File Upload Status

Retrieves file upload status from Frame.io v4.

```
POST https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/get-file-upload-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frame.io v4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/get-file-upload-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/get-file-upload-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes |  |
| `fileId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filetype": "string",
      "id": "string",
      "uploadComplete": true,
      "uploadCompletedAt": "2026-05-07T12:00:00.000Z",
      "uploadedAt": "2026-05-07T12:00:00.000Z",
      "uploadFailed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filetype` | string | File type |
| `id` | string | File ID |
| `uploadComplete` | boolean | Indicates if upload is complete |
| `uploadCompletedAt` | date | Timestamp when the asset was successfully uploaded |
| `uploadedAt` | date | Timestamp when the operation started |
| `uploadFailed` | boolean | Indicates if upload failed |

## Native endpoint

Through the native Frame.io v4 API, this operation is `GET /accounts/:accountId/files/:fileId/status` (base URL `https://api.frame.io/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-upload-status.md) for the provider-specific parameters and requirements.

