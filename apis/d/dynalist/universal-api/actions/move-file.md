# Dynalist: Move File

Moves a file or folder in Dynalist.

```
POST https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/move-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dynalist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/move-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileType": "string",
    "fileId": "string",
    "parentId": "string",
    "index": "-1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/move-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileType": "string",
      "fileId": "string",
      "parentId": "string",
      "index": "-1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileType` | string | yes | Type of file to move: document or folder. |
| `fileId` | string | yes | ID of the document or folder to move. |
| `parentId` | string | yes | Target parent folder ID. |
| `index` | number | yes | Zero-indexed destination position; use -1 for the end. Default: `-1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_code": "string",
      "_msg": "string",
      "created": [
        "string"
      ],
      "results": [
        true
      ]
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
| `created` | array<string> |  |
| `results` | array<boolean> |  |

## Native endpoint

Through the native Dynalist API, this operation is `POST /file/edit` (base URL `https://dynalist.io/api/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-file.md) for the provider-specific parameters and requirements.

