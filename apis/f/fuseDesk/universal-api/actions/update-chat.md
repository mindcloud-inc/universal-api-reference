# FuseDesk: Update Chat

Updates an existing chat in FuseDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/update-chat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FuseDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/update-chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/update-chat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `caseId` | number | no | Related case ID. |
| `chatId` | string | yes | The FuseDesk chat ID. |
| `clientName` | string | no | Client display name. |
| `contactUuid` | string | no | Associated contact UUID. |
| `departmentId` | number | no | Assigned department ID. |
| `repId` | number | no | Assigned rep user ID. |
| `title` | string | no | Chat title. |
| `unseen` | number | no | Unseen message count. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native FuseDesk API returns.

## Native endpoint

Through the native FuseDesk API, this operation is `POST /api/v1/chats/:chatId` (base URL `https://{{credentials.appName}}.fusedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-chat.md) for the provider-specific parameters and requirements.

