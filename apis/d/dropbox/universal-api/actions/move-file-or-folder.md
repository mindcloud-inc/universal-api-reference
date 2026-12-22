# Dropbox: Move File or Folder

Moves a file or folder in Dropbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/move-file-or-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/move-file-or-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromPath": "/MindCloud Dropbox Test/dropbox-stage3-20260306-171004/copy-target.txt",
    "toPath": "/MindCloud Dropbox Test/dropbox-stage3-20260306-171004/moved-target.txt"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/move-file-or-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromPath": "/MindCloud Dropbox Test/dropbox-stage3-20260306-171004/copy-target.txt",
      "toPath": "/MindCloud Dropbox Test/dropbox-stage3-20260306-171004/moved-target.txt"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromPath` | string | yes | Source Dropbox path to move. Example: `/MindCloud Dropbox Test/dropbox-stage3-20260306-171004/copy-target.txt`. |
| `toPath` | string | yes | Destination Dropbox path after the move. Example: `/MindCloud Dropbox Test/dropbox-stage3-20260306-171004/moved-target.txt`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `autorename` | boolean | no | Automatically rename the moved item on conflict. Default: `false`. Example: `false`. |
| `allowOwnershipTransfer` | boolean | no | Allow Dropbox to transfer ownership when needed. Default: `false`. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientModified": "2026-05-07T12:00:00.000Z",
      "contentHash": "string",
      "id": "string",
      "isDownloadable": true,
      "name": "Ava Chen",
      "pathDisplay": "string",
      "pathLower": "string",
      "rev": "string",
      "serverModified": "2026-05-07T12:00:00.000Z",
      "size": 1,
      "tag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientModified` | date |  |
| `contentHash` | string |  |
| `id` | string |  |
| `isDownloadable` | boolean |  |
| `name` | string |  |
| `pathDisplay` | string |  |
| `pathLower` | string |  |
| `rev` | string |  |
| `serverModified` | date |  |
| `size` | number |  |
| `tag` | string |  |

## Native endpoint

Through the native Dropbox API, this operation is `POST /files/move_v2` (base URL `https://api.dropboxapi.com/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-file-or-folder.md) for the provider-specific parameters and requirements.

