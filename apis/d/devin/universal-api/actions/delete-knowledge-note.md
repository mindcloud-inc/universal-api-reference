# Devin: Delete Knowledge Note

Deletes an existing knowledge note from Devin.

```
POST https://connect.mindcloud.co/v2/universal/apps/devin/actions/delete-knowledge-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Devin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devin/actions/delete-knowledge-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "noteId": "string",
    "orgId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devin/actions/delete-knowledge-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "noteId": "string",
      "orgId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `noteId` | string | yes | Knowledge note ID. |
| `orgId` | string | yes | Devin organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access_type": "string",
      "body": "string",
      "created_at": 1,
      "folder_id": "string",
      "folder_path": "string",
      "is_enabled": true,
      "name": "Ava Chen",
      "note_id": "string",
      "org_id": "string",
      "trigger": "string",
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_type` | string | Access scope. |
| `body` | string | Knowledge note body. |
| `created_at` | number | Creation timestamp. |
| `folder_id` | string | Folder ID when returned. |
| `folder_path` | string | Folder path. |
| `is_enabled` | boolean | Whether the note is enabled. |
| `name` | string | Knowledge note name. |
| `note_id` | string | Deleted knowledge note ID. |
| `org_id` | string | Organization ID. |
| `trigger` | string | Knowledge note trigger. |
| `updated_at` | number | Update timestamp. |

## Native endpoint

Through the native Devin API, this operation is `DELETE /v3/organizations/:org_id/knowledge/notes/:note_id` (base URL `https://api.devin.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-knowledge-note.md) for the provider-specific parameters and requirements.

