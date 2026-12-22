# Recallai: List Recordings

Retrieves recordings from Recallai.

```
POST https://connect.mindcloud.co/v2/universal/apps/recallai/actions/list-recordings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recallai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recallai/actions/list-recordings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recallai/actions/list-recordings/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "bot": "string",
      "completedAt": "string",
      "createdAt": "string",
      "desktopSdkUpload": {},
      "expiresAt": "string",
      "id": "string",
      "mediaShortcuts": {},
      "metadata": {},
      "realtimeEndpoints": [
        "string"
      ],
      "startedAt": "string",
      "status": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bot` | string |  |
| `completedAt` | string |  |
| `createdAt` | string |  |
| `desktopSdkUpload` | object |  |
| `expiresAt` | string |  |
| `id` | string |  |
| `mediaShortcuts` | object |  |
| `metadata` | object |  |
| `realtimeEndpoints` | array |  |
| `startedAt` | string |  |
| `status` | object |  |

## Native endpoint

Through the native Recallai API, this operation is `GET /api/v1/recording/` (base URL `https://{{credentials.workspaceRegion}}.recall.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recordings.md) for the provider-specific parameters and requirements.

