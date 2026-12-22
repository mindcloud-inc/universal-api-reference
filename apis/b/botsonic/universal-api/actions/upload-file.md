# Botsonic: Upload File

Uploads a file as bot data in Botsonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/upload-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botsonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/upload-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "data_123",
    "botId": "bot_123",
    "fileUrl": "https://example.com/file.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/upload-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "data_123",
      "botId": "bot_123",
      "fileUrl": "https://example.com/file.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Upload identifier. Example: `data_123`. |
| `botId` | string | yes | Bot identifier. Example: `bot_123`. |
| `fileUrl` | string | yes | URL of the file to upload. Example: `https://example.com/file.pdf`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileName` | string | no | Optional file name. Example: `file.pdf`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Botsonic API returns.

## Native endpoint

Through the native Botsonic API, this operation is `POST /v1/business/bot-data/upload-file` (base URL `https://api.botsonic.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-file.md) for the provider-specific parameters and requirements.

