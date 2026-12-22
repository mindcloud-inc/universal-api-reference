# Mona AI: Get Folder Contents

Retrieves folder contents from Mona AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-folder-contents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-folder-contents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": "string",
    "permission": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-folder-contents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": "string",
      "permission": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | yes | Knowledge folder identifier to inspect. |
| `includeFiles` | boolean | no | Whether to include files in folder contents. |
| `includeSubfolders` | boolean | no | Whether to include nested folders. |
| `permission` | string | yes | Mona permission string required by the folder contents endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "contents": [
          {}
        ],
        "folderPath": [
          "string"
        ]
      },
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Folder content result container. |
| `data.contents` | array<object> | Folder content entries. |
| `data.folderPath` | array<string> | Path segments for the folder. |
| `message` | string | Folder content retrieval status message. |
| `success` | boolean | Whether Mona retrieved the folder contents. |

## Native endpoint

Through the native Mona AI API, this operation is `POST /companyKnowledge/getFolderContents` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-folder-contents.md) for the provider-specific parameters and requirements.

