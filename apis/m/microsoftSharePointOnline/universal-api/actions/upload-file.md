# Microsoft SharePoint Online: Upload File

Uploads a file to Microsoft SharePoint Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/upload-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft SharePoint Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/upload-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveId": "driveId",
    "folderPath": "Shared Documents",
    "fileName": "report.pdf",
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/upload-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "driveId": "driveId",
      "folderPath": "Shared Documents",
      "fileName": "report.pdf",
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `driveId` | string | yes | Microsoft Graph drive ID for the SharePoint document library. Example: `driveId`. |
| `folderPath` | string | yes | Destination folder path under the drive root. Use an empty value for the root. Example: `Shared Documents`. |
| `fileName` | string | yes | Name to use for the uploaded file. Example: `report.pdf`. |
| `content` | file | yes | Plain base64 file content or a direct HTTPS download URL accessible without additional headers. The file is sent as binary bytes. A URL keeps file bytes out of the JSON request body; a web page or sign-in link is not a direct download URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdDateTime": "2026-05-07T12:00:00.000Z",
      "file": {},
      "id": "string",
      "lastModifiedDateTime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "parentReference": {},
      "size": 1,
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDateTime` | date |  |
| `file` | object |  |
| `id` | string |  |
| `lastModifiedDateTime` | date |  |
| `name` | string |  |
| `parentReference` | object |  |
| `size` | number |  |
| `webUrl` | string |  |

## Native endpoint

Through the native Microsoft SharePoint Online API, this operation is `PUT /v1.0/drives/{{driveId}}/root:/{{folderPath}}/{{fileName}}:/content` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-file.md) for the provider-specific parameters and requirements.

