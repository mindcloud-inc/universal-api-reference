# Dynalist: List Documents And Folders

Retrieves documents and folders from Dynalist.

```
POST https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/list-documents-and-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dynalist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/list-documents-and-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/list-documents-and-folders/run', {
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
      "_code": "string",
      "_msg": "string",
      "files": [
        {}
      ],
      "root_file_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_code` | string |  |
| `_msg` | string |  |
| `files` | array<object> |  |
| `root_file_id` | string |  |

## Native endpoint

Through the native Dynalist API, this operation is `POST /file/list` (base URL `https://dynalist.io/api/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-documents-and-folders.md) for the provider-specific parameters and requirements.

