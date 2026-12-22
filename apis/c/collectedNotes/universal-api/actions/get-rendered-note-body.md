# Collected Notes: Get Rendered Note Body



```
POST https://connect.mindcloud.co/v2/universal/apps/collectedNotes/actions/get-rendered-note-body/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Collected Notes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collectedNotes/actions/get-rendered-note-body/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": 1,
    "noteId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/collectedNotes/actions/get-rendered-note-body/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": 1,
      "noteId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | number | yes |  |
| `noteId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "note": {
        "body": "string",
        "createdAt": "2026-05-07T12:00:00.000Z",
        "headline": "string",
        "id": 1,
        "path": "string",
        "siteId": 1,
        "title": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z",
        "url": "https://example.com",
        "userId": 1,
        "visibility": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `note.body` | string |  |
| `note.createdAt` | date |  |
| `note.headline` | string |  |
| `note.id` | number |  |
| `note.path` | string |  |
| `note.siteId` | number |  |
| `note.title` | string |  |
| `note.updatedAt` | date |  |
| `note.url` | string |  |
| `note.userId` | number |  |
| `note.visibility` | string |  |

## Native endpoint

Through the native Collected Notes API, this operation is `GET /sites/:siteId/notes/:noteId/body` (base URL `https://collectednotes.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rendered-note-body.md) for the provider-specific parameters and requirements.

