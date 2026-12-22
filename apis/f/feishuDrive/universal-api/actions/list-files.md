# Feishu Drive: List Files

Retrieves files from Feishu Drive.

```
POST https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/list-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feishu Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/list-files/run', {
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
| `folderToken` | string | no | Optional folder token. Leave empty to list the root Drive folder. |
| `pageSize` | number | no | Optional page size for paginated folder listings. |
| `pageToken` | string | no | Optional page token returned by a previous list call. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "files": [
          {
            "created_time": "string",
            "modified_time": "string",
            "name": "Ava Chen",
            "owner_id": "string",
            "parent_token": "string",
            "token": "string",
            "type": "string",
            "url": "https://example.com"
          }
        ],
        "has_more": true
      },
      "msg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data.files[].created_time` | string |  |
| `data.files[].modified_time` | string |  |
| `data.files[].name` | string |  |
| `data.files[].owner_id` | string |  |
| `data.files[].parent_token` | string |  |
| `data.files[].token` | string |  |
| `data.files[].type` | string |  |
| `data.files[].url` | string |  |
| `data.has_more` | boolean |  |
| `msg` | string |  |

## Native endpoint

Through the native Feishu Drive API, this operation is `GET /drive/v1/files` (base URL `https://open.feishu.cn/open-apis`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-files.md) for the provider-specific parameters and requirements.

