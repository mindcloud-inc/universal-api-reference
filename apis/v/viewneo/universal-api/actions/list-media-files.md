# Viewneo: List Media Files

Retrieves media files and folders from Viewneo.

```
POST https://connect.mindcloud.co/v2/universal/apps/viewneo/actions/list-media-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewneo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewneo/actions/list-media-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewneo/actions/list-media-files/run', {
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
      "attachable": {
        "comment": "string",
        "companyId": 1,
        "createdAt": "string",
        "deletedAt": {},
        "id": 1,
        "isAdvertised": 1,
        "isDefault": 1,
        "isDemo": 1,
        "isShared": 1,
        "label": {},
        "name": "Ava Chen",
        "numberOfEntries": 1,
        "playbackEntryCount": 1,
        "playbackOrder": 1,
        "playbackRule": 1,
        "type": 1,
        "updatedAt": "string"
      },
      "attachableId": 1,
      "attachableType": "string",
      "companyId": 1,
      "createdAt": "string",
      "deletedAt": {},
      "id": 1,
      "isDefault": 1,
      "isDemo": 1,
      "isHidden": 1,
      "isLocked": 1,
      "isShared": 1,
      "mediaFileIdAsParentDirectory": 1,
      "name": "Ava Chen",
      "status": 1,
      "thumbnailExtension": {},
      "thumbnailHash": {},
      "thumbnailMimeType": {},
      "type": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachable.comment` | string |  |
| `attachable.companyId` | number |  |
| `attachable.createdAt` | string |  |
| `attachable.deletedAt` | object |  |
| `attachable.id` | number |  |
| `attachable.isAdvertised` | number |  |
| `attachable.isDefault` | number |  |
| `attachable.isDemo` | number |  |
| `attachable.isShared` | number |  |
| `attachable.label` | object |  |
| `attachable.name` | string |  |
| `attachable.numberOfEntries` | number |  |
| `attachable.playbackEntryCount` | number |  |
| `attachable.playbackOrder` | number |  |
| `attachable.playbackRule` | number |  |
| `attachable.type` | number |  |
| `attachable.updatedAt` | string |  |
| `attachableId` | number |  |
| `attachableType` | string |  |
| `companyId` | number |  |
| `createdAt` | string |  |
| `deletedAt` | object |  |
| `id` | number |  |
| `isDefault` | number |  |
| `isDemo` | number |  |
| `isHidden` | number |  |
| `isLocked` | number |  |
| `isShared` | number |  |
| `mediaFileIdAsParentDirectory` | number |  |
| `name` | string |  |
| `status` | number |  |
| `thumbnailExtension` | object |  |
| `thumbnailHash` | object |  |
| `thumbnailMimeType` | object |  |
| `type` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Viewneo API, this operation is `GET /mediafile` (base URL `https://cloud.viewneo.com/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-media-files.md) for the provider-specific parameters and requirements.

