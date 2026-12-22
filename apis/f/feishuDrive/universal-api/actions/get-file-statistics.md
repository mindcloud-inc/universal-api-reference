# Feishu Drive: Get File Statistics

Retrieves file statistics from Feishu Drive.

```
POST https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/get-file-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feishu Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/get-file-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileToken": "string",
    "fileType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/get-file-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileToken": "string",
      "fileType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileToken` | string | yes | Drive file token to inspect statistics for. |
| `fileType` | string | yes | Drive file type such as file, folder, or docx. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "file_token": "string",
        "file_type": "string",
        "statistics": {
          "like_count": 1,
          "like_count_today": 1,
          "pv": 1,
          "pv_today": 1,
          "timestamp": 1,
          "uv": 1,
          "uv_today": 1
        }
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
| `data.file_token` | string |  |
| `data.file_type` | string |  |
| `data.statistics.like_count` | number |  |
| `data.statistics.like_count_today` | number |  |
| `data.statistics.pv` | number |  |
| `data.statistics.pv_today` | number |  |
| `data.statistics.timestamp` | number |  |
| `data.statistics.uv` | number |  |
| `data.statistics.uv_today` | number |  |
| `msg` | string |  |

## Native endpoint

Through the native Feishu Drive API, this operation is `GET /drive/v1/files/:file_token/statistics` (base URL `https://open.feishu.cn/open-apis`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-statistics.md) for the provider-specific parameters and requirements.

