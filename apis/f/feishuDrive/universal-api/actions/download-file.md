# Feishu Drive: Download File

Retrieves a file download from Feishu Drive.

```
POST https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/download-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feishu Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/download-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileToken": "boxcnabCdefgabcef"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/download-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileToken": "boxcnabCdefgabcef"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileToken` | string | yes | The Feishu Drive file_token for the file to download. Example: `boxcnabCdefgabcef`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Feishu Drive API, this operation is `GET /drive/v1/files/:file_token/download` (base URL `https://open.feishu.cn/open-apis`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-file.md) for the provider-specific parameters and requirements.

