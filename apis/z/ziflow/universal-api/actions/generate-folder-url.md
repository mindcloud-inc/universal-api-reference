# Ziflow: Generate Folder URL

Retrieves a folder URL from Ziflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/generate-folder-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/generate-folder-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/generate-folder-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The folder ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folder_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folder_url` | string |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /folders/:id/folder-url` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-folder-url.md) for the provider-specific parameters and requirements.

