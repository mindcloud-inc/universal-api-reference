# Pastebin: Create Paste In Folder

Creates a paste in a Pastebin folder.

```
POST https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/create-paste-in-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pastebin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/create-paste-in-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pasteContent": "string",
    "folderKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/create-paste-in-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pasteContent": "string",
      "folderKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pasteContent` | string | yes | The text content to include in the folder paste. |
| `folderKey` | string | yes | Existing Pastebin folder key for the destination folder. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pastebin API returns.

## Native endpoint

Through the native Pastebin API, this operation is `POST /api_post.php` (base URL `https://pastebin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-paste-in-folder.md) for the provider-specific parameters and requirements.

