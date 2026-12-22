# Twist: Get Workspace

Retrieves a workspace from Twist by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | number | yes | The id of the workspace. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarUrls": {
        "s195": "https://example.com",
        "s35": "https://example.com",
        "s60": "https://example.com",
        "s640": "https://example.com"
      },
      "color": 1,
      "createdTs": 1,
      "creator": 1,
      "defaultChannel": 1,
      "defaultConversation": 1,
      "id": 1,
      "name": "Ava Chen",
      "plan": "string",
      "security": {
        "guestsSupported": true,
        "usersCanInstallIntegrations": true,
        "usersCanInvite": true
      },
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrls.s195` | string |  |
| `avatarUrls.s35` | string |  |
| `avatarUrls.s60` | string |  |
| `avatarUrls.s640` | string |  |
| `color` | number |  |
| `createdTs` | number |  |
| `creator` | number |  |
| `defaultChannel` | number |  |
| `defaultConversation` | number |  |
| `id` | number |  |
| `name` | string |  |
| `plan` | string |  |
| `security.guestsSupported` | boolean |  |
| `security.usersCanInstallIntegrations` | boolean |  |
| `security.usersCanInvite` | boolean |  |
| `version` | number |  |

## Native endpoint

Through the native Twist API, this operation is `GET /workspaces/getone` (base URL `https://api.twist.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

