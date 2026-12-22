# LunaNotes: List Notes

Retrieves notes from LunaNotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LunaNotes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `draft` | boolean | no | Filter by draft status. |
| `include` | string | no | Comma-separated list of related resources to include. |
| `isPublic` | boolean | no | Filter by public visibility status. |
| `status` | string | no | Filter by note lifecycle status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorId": "string",
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "draft": true,
      "icon": "string",
      "iconColor": "string",
      "id": "string",
      "isPublic": true,
      "json": {},
      "published": true,
      "status": "string",
      "timeEnd": 1,
      "timeStart": 1,
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "v": "string",
      "videoId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorId` | string | Author user ID. |
| `content` | string | HTML content for the note. |
| `createdAt` | date | Timestamp when the note was created. |
| `draft` | boolean | Whether the note is still a draft. |
| `icon` | string | Note icon identifier. |
| `iconColor` | string | Note icon color. |
| `id` | string | Unique identifier for the note. |
| `isPublic` | boolean | Whether the note is publicly accessible. |
| `json` | object | Structured editor content when available. |
| `published` | boolean | Whether the note is published. |
| `status` | string | Note lifecycle status. |
| `timeEnd` | number | End time in seconds for video-linked notes. |
| `timeStart` | number | Start time in seconds for video-linked notes. |
| `title` | string | Note title. |
| `updatedAt` | date | Timestamp when the note was last updated. |
| `v` | string | Associated YouTube video ID. |
| `videoId` | string | Associated video ID. |

## Native endpoint

Through the native LunaNotes API, this operation is `GET /v1/notes` (base URL `https://api.lunanotes.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notes.md) for the provider-specific parameters and requirements.

