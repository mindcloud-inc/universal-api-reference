# Locu: Create Note

Creates a new note in Locu.

```
POST https://connect.mindcloud.co/v2/universal/apps/locu/actions/create-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Locu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/locu/actions/create-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/locu/actions/create-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Initial markdown text content |
| `icon` | string | no | Icon for the note |
| `color` | string | no | Hex color for the icon |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Optional custom ID for the note |
| `folderId` | string | no | Parent folder ID |
| `keepBreaks` | boolean | no | Preserve extra blank lines as empty paragraphs Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "icon": "string",
      "id": "string",
      "markdown": "string",
      "name": "Ava Chen",
      "text": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string | Note icon color |
| `createdAt` | date | Note creation timestamp |
| `icon` | string | Note icon |
| `id` | string | Note ID |
| `markdown` | string | Markdown note content |
| `name` | string | Note title |
| `text` | string | Plain text note content |
| `updatedAt` | date | Note last update timestamp |

## Native endpoint

Through the native Locu API, this operation is `POST /notes` (base URL `https://api.locu.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-note.md) for the provider-specific parameters and requirements.

