# Digital Samba: Get bookmarks

Retrieves recording bookmarks from Digital Samba.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-bookmarks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Samba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-bookmarks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recording": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-bookmarks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recording": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recording` | string | yes | Recording path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookmark": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "participantId": "string",
      "sessionId": "string",
      "time": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookmark` | string | Bookmark text. |
| `createdAt` | date | Creation timestamp. |
| `id` | string | Bookmark identifier. |
| `participantId` | string | Participant identifier. |
| `sessionId` | string | Session identifier. |
| `time` | number | Bookmark time offset. |

## Native endpoint

Through the native Digital Samba API, this operation is `GET /recordings/:recording/bookmarks` (base URL `https://api.digitalsamba.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bookmarks.md) for the provider-specific parameters and requirements.

