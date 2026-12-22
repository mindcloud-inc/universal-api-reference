# Typebot: Get Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/typebot/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typebot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typebot/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typebot/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | Workspace ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isPastDue": true,
      "isSuspended": true,
      "lastActivityAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "plan": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `id` | string |  |
| `isPastDue` | boolean |  |
| `isSuspended` | boolean |  |
| `lastActivityAt` | date |  |
| `name` | string |  |
| `plan` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Typebot API, this operation is `GET /v1/workspaces/:workspaceId` (base URL `https://app.typebot.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

