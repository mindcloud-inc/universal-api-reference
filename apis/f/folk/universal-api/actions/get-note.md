# folk: Get Note

Retrieves a specific note from folk.

```
POST https://connect.mindcloud.co/v2/universal/apps/folk/actions/get-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a folk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/folk/actions/get-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "noteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/folk/actions/get-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "noteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `noteId` | string | yes | The ID of the note to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": {},
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "entity": {},
      "id": "string",
      "parentNote": {},
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object |  |
| `content` | string |  |
| `createdAt` | date |  |
| `entity` | object |  |
| `id` | string |  |
| `parentNote` | object |  |
| `visibility` | string |  |

## Native endpoint

Through the native folk API, this operation is `GET /v1/notes/:noteId` (base URL `https://api.folk.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-note.md) for the provider-specific parameters and requirements.

