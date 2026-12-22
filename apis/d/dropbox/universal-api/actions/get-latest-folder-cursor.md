# Dropbox: Get Latest Folder Cursor

Retrieves the latest cursor for a Dropbox folder.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/get-latest-folder-cursor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/get-latest-folder-cursor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/get-latest-folder-cursor/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | no | The folder path or ID to get a latest cursor for. Leave blank to use the root folder. Example: `/Projects`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cursor` | string |  |

## Native endpoint

Through the native Dropbox API, this operation is `POST /files/list_folder/get_latest_cursor` (base URL `https://api.dropboxapi.com/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-folder-cursor.md) for the provider-specific parameters and requirements.

