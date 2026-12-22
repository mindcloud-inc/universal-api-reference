# Agentset: Create File Upload URL

Creates a presigned file upload URL in Agentset.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentset/actions/create-file-upload-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agentset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentset/actions/create-file-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contentType": "string",
    "fileName": "Ava Chen",
    "fileSize": 1,
    "namespaceId": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentset/actions/create-file-upload-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contentType": "string",
      "fileName": "Ava Chen",
      "fileSize": 1,
      "namespaceId": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentType` | string | yes | The MIME type of the file. |
| `fileName` | string | yes | The file name for the presigned upload URL. |
| `fileSize` | number | yes | The file size in bytes. |
| `namespaceId` | string | yes | The Agentset namespace ID, prefixed with ns_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "key": "string",
        "url": "https://example.com"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.key` | string |  |
| `data.url` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Agentset API, this operation is `POST /v1/namespace/:namespaceId/uploads` (base URL `https://api.agentset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-file-upload-url.md) for the provider-specific parameters and requirements.

