# MantisBT: Delete Issue Note

Deletes an issue note from MantisBT.

```
POST https://connect.mindcloud.co/v2/universal/apps/mantisBT/actions/delete-issue-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MantisBT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mantisBT/actions/delete-issue-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "issueId": 1,
    "issueNoteId": 1,
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mantisBT/actions/delete-issue-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "issueId": 1,
      "issueNoteId": 1,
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
| `issueId` | number | yes | ID of the issue that owns the note |
| `issueNoteId` | number | yes | ID of the note to delete |
| `text` | string | yes | Text of the note being deleted |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MantisBT API returns.

## Native endpoint

Through the native MantisBT API, this operation is `DELETE /issues/{issue_id}/notes/{issue_note_id}` (base URL `{{credentials.baseUrl}}/api/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-issue-note.md) for the provider-specific parameters and requirements.

