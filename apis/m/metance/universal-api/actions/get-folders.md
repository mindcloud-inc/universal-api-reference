# Metance: Get Folders

Retrieves folders from the current Metance workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metance `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-folders/run', {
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
      "contentCount": 1,
      "folderLevel": 1,
      "folderName": "Ava Chen",
      "iconUrl": "https://example.com",
      "id": 1,
      "isGlobalShare": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentCount` | number | Content count |
| `folderLevel` | number | Folder level |
| `folderName` | string | Folder name |
| `iconUrl` | string | Folder icon URL |
| `id` | number | Folder ID |
| `isGlobalShare` | boolean | Whether the folder is globally shared |

## Native endpoint

Through the native Metance API, this operation is `GET /folders` (base URL `https://api.metance.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-folders.md) for the provider-specific parameters and requirements.

