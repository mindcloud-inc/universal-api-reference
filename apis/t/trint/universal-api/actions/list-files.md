# Trint: List Files

Retrieves files from your Trint account.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | no | When used with a shared drive, only list files inside the specified folder. |
| `sharedDriveId` | string | no | Only list files accessible via the specified shared drive. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "duration": 1,
      "excerpt": "string",
      "fileType": "string",
      "folderId": "string",
      "id": "string",
      "language": "string",
      "metadata": "string",
      "notes": "string",
      "timecode": "string",
      "timecodeOffsetEnabled": true,
      "title": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date | Creation timestamp. |
| `duration` | number | Transcript duration in milliseconds. |
| `excerpt` | string | Transcript excerpt preview. |
| `fileType` | string | Trint file type. |
| `folderId` | string | Folder identifier when present. |
| `id` | string | Trint file identifier. |
| `language` | string | Transcript language code. |
| `metadata` | string | User-supplied transcript metadata. |
| `notes` | string | Transcript notes. |
| `timecode` | string | Transcript start timecode. |
| `timecodeOffsetEnabled` | boolean | Whether timecode offset is enabled. |
| `title` | string | Transcript title. |
| `updated` | date | Last update timestamp. |
| `workspaceId` | string | Shared drive identifier when present. |

## Native endpoint

Through the native Trint API, this operation is `GET /transcripts/` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-files.md) for the provider-specific parameters and requirements.

