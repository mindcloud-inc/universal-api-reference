# Wrike: Update Comment

Updates an existing comment in Wrike.

```
POST https://connect.mindcloud.co/v2/universal/apps/wrike/actions/update-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wrike `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrike/actions/update-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "commentId": "string",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrike/actions/update-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "commentId": "string",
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
| `commentId` | string | yes | Wrike comment ID. |
| `text` | string | yes | Comment text, cannot be empty |
| `plainText` | boolean | no | Treat comment text as plain text |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorId": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "direction": "string",
      "emailSubject": "ava@example.com",
      "folderId": "string",
      "id": "string",
      "taskId": "string",
      "text": "string",
      "type": "string",
      "updatedDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorId` | string |  |
| `createdDate` | date |  |
| `direction` | string |  |
| `emailSubject` | string |  |
| `folderId` | string |  |
| `id` | string |  |
| `taskId` | string |  |
| `text` | string |  |
| `type` | string |  |
| `updatedDate` | date |  |

## Native endpoint

Through the native Wrike API, this operation is `PUT /comments/:commentId` (base URL `https://{{credentials.accessTokenRequest.host}}/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-comment.md) for the provider-specific parameters and requirements.

