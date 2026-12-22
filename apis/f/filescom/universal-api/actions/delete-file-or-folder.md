# Files.com: Delete File or Folder

Deletes a file or folder from Files.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/filescom/actions/delete-file-or-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Files.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filescom/actions/delete-file-or-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "path": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filescom/actions/delete-file-or-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "path": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | yes | File or folder path to delete, without leading or trailing slashes. |
| `recursive` | boolean | no | Delete folder contents recursively when true. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Files.com API returns.

## Native endpoint

Through the native Files.com API, this operation is `DELETE /files/:path` (base URL `{{credentials.siteUrl}}/api/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-file-or-folder.md) for the provider-specific parameters and requirements.

