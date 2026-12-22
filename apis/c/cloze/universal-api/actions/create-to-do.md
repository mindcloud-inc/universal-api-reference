# Cloze: Create To Do

Creates a to-do in Cloze.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloze/actions/create-to-do/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloze/actions/create-to-do/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloze/actions/create-to-do/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subject` | string | no | Subject or description for this To Do. |
| `when` | string | no | Reminder date/time or someday marker. Example: `2026-03-19T09:00:00Z`. |
| `participants[]` | array<string> | no | People or companies related to the To Do. |
| `assignee` | string | no | Cloze user this To Do is assigned to. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorcode": 1,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorcode` | number | Error code. 0 means success. |
| `message` | string | Human-readable error description when the request fails. |

## Native endpoint

Through the native Cloze API, this operation is `POST /v1/timeline/todo/create` (base URL `https://api.cloze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-to-do.md) for the provider-specific parameters and requirements.

