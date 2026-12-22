# Crowdin: Add Storage

Uploads a file to Crowdin storage.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/add-storage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crowdin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/add-storage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileName": "Ava Chen",
    "fileContentBase64": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/add-storage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileName": "Ava Chen",
      "fileContentBase64": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileName` | string | yes |  |
| `contentType` | string | no | Default: `application/octet-stream`. |
| `fileContentBase64` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fileName": "Ava Chen",
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fileName` | string |  |
| `id` | number |  |

## Native endpoint

Through the native Crowdin API, this operation is `POST /storages` (base URL `https://api.crowdin.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-storage.md) for the provider-specific parameters and requirements.

