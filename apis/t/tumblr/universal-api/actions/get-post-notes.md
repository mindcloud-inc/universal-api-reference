# Tumblr: Get Post Notes

Retrieves notes for a Tumblr post.

```
POST https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/get-post-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tumblr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/get-post-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blogIdentifier": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/get-post-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blogIdentifier": "string",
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
| `blogIdentifier` | string | yes | Any blog identifier. |
| `id` | string | yes | The post ID to fetch notes for. |
| `mode` | list<string> | no | Response formatting mode for the returned notes. One of: `all`, `conversation`, `likes`, `reblogs_with_tags`, `rollup`. Default: `all`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `beforeTimestamp` | number | no | Fetch notes created before this Unix timestamp in seconds. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canHideOrDeleteNotes": true,
      "canSubscribe": true,
      "conversationalNotificationsEnabled": true,
      "isSubscribed": true,
      "notes": [
        {
          "avatarShape": "string",
          "avatarUrl": {
            "size128": "https://example.com",
            "size64": "https://example.com"
          },
          "blogName": "Ava Chen",
          "blogUrl": "https://example.com",
          "blogUuid": "string",
          "followed": true,
          "timestamp": 1,
          "type": "string"
        }
      ],
      "totalNotes": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canHideOrDeleteNotes` | boolean |  |
| `canSubscribe` | boolean |  |
| `conversationalNotificationsEnabled` | boolean |  |
| `isSubscribed` | boolean |  |
| `notes[].avatarShape` | string |  |
| `notes[].avatarUrl.size128` | string |  |
| `notes[].avatarUrl.size64` | string |  |
| `notes[].blogName` | string |  |
| `notes[].blogUrl` | string |  |
| `notes[].blogUuid` | string |  |
| `notes[].followed` | boolean |  |
| `notes[].timestamp` | number |  |
| `notes[].type` | string |  |
| `totalNotes` | number |  |

## Native endpoint

Through the native Tumblr API, this operation is `GET /v2/blog/:blogIdentifier/notes` (base URL `https://api.tumblr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post-notes.md) for the provider-specific parameters and requirements.

