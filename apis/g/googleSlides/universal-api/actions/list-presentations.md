# Google Slides: List Presentations

Lists the Google Slides presentations the connection can access, excluding trashed files.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/list-presentations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Slides `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/list-presentations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSlides/actions/list-presentations/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderBy` | string | no | Comma-separated sort keys: createdTime, folder, modifiedByMeTime, modifiedTime, name, name_natural, quotaBytesUsed, recency, sharedWithMeTime, starred, viewedByMeTime. Append desc to reverse a key. Example: `modifiedTime desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "modifiedTime": "2026-05-07T12:00:00.000Z",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "starred": true,
      "webViewLink": "https://example.com",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | The presentation title. |
| `modifiedTime` | date | When the presentation was last modified. |
| `createdTime` | date | When the presentation was created. |
| `starred` | boolean | Whether the user starred the presentation. |
| `webViewLink` | string | Link to open the presentation in Google Slides. |
| `id` | string | The presentation ID. |

## Native endpoint

Through the native Google Slides API, this operation is `GET /drive/v3/files` (base URL `https://www.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-presentations.md) for the provider-specific parameters and requirements.

