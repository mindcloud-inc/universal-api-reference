# Pabbly Hook: Rename Folder



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/rename-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Hook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/rename-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": "664ef8fd7db74e5fd61ae0ad",
    "name": "Operations archive"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/rename-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": "664ef8fd7db74e5fd61ae0ad",
      "name": "Operations archive"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | yes | Folder ID from Pabbly Hook. Example: `664ef8fd7db74e5fd61ae0ad`. |
| `name` | string | yes | New folder name. Example: `Operations archive`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folder": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folder` | object | Renamed folder object. |
| `message` | string | Pabbly Hook folder rename confirmation message. |

## Native endpoint

Through the native Pabbly Hook API, this operation is `PUT /api/v1/folders/rename/:folderId` (base URL `https://hook.pabbly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rename-folder.md) for the provider-specific parameters and requirements.

