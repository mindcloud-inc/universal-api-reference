# Google Drive: Export File

Exports a Google Workspace document from Google Drive.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/export-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/export-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string",
    "mimeType": "application/pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/export-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string",
      "mimeType": "application/pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | list | yes | Select one Google Workspace file or pass its single ID string, for example {"fileId":"your-file-id"}. This dropdown selects one value; arrays and batches are not supported. Run a separate export for each file. With drive.file access, the file must be created by or explicitly authorized to this app. |
| `mimeType` | list | yes | The export format to request from Google Drive files.export. One of: `application/pdf`, `application/rtf`, `application/vnd.oasis.opendocument.text`, `application/vnd.openxmlformats-officedocument.presentationml.presentation`, `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`, `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, `text/plain`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Google Drive API returns.

## Native endpoint

Through the native Google Drive API, this operation is `GET /drive/v3/files/:fileId/export` (base URL `https://www.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-file.md) for the provider-specific parameters and requirements.

