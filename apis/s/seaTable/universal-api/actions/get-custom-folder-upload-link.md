# SeaTable: Get Custom Folder Upload Link

Retrieves an upload link for a SeaTable custom folder.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/get-custom-folder-upload-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/get-custom-folder-upload-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/get-custom-folder-upload-link/run', {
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
      "parentPath": "string",
      "relativePath": "string",
      "uploadLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `parentPath` | string |  |
| `relativePath` | string |  |
| `uploadLink` | string |  |

## Native endpoint

Through the native SeaTable API, this operation is `GET /api/v2.1/dtable/custom/app-upload-link/` (base URL `https://cloud.seatable.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-folder-upload-link.md) for the provider-specific parameters and requirements.

