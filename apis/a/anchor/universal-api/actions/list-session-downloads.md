# Anchor: List Session Downloads

Retrieves session downloads from Anchor.

```
POST https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-session-downloads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anchor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-session-downloads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anchor/actions/list-session-downloads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "items": [
        {
          "created_at": "string",
          "duration": 1,
          "file_link": "https://example.com",
          "id": "string",
          "origin_url": "https://example.com",
          "original_download_url": "https://example.com",
          "original_file_name": "Ava Chen",
          "size": 1,
          "suggested_file_name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `items[].created_at` | string |  |
| `items[].duration` | number |  |
| `items[].file_link` | string |  |
| `items[].id` | string |  |
| `items[].origin_url` | string |  |
| `items[].original_download_url` | string |  |
| `items[].original_file_name` | string |  |
| `items[].size` | number |  |
| `items[].suggested_file_name` | string |  |

## Native endpoint

Through the native Anchor API, this operation is `GET /v1/sessions/:sessionId/downloads` (base URL `https://api.anchorbrowser.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-session-downloads.md) for the provider-specific parameters and requirements.

