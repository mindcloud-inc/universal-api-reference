# SeaTable: List Files from Folder

Lists files from a SeaTable custom folder.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/list-files-from-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/list-files-from-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/list-files-from-folder/run', {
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
      "dir": [
        {}
      ],
      "file": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dir` | array<object> |  |
| `file` | array<object> |  |

## Native endpoint

Through the native SeaTable API, this operation is `GET /api/v2.1/dtable/custom/app-asset-dir/` (base URL `https://cloud.seatable.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-files-from-folder.md) for the provider-specific parameters and requirements.

