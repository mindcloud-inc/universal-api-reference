# Microsoft Teams: List Chat Installed Apps

Retrieves installed apps for a Microsoft Teams chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-chat-installed-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Teams `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-chat-installed-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "19:abc123@thread.v2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-chat-installed-apps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "19:abc123@thread.v2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | string | yes | Microsoft Teams chat ID. Example: `19:abc123@thread.v2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "consentedPermissionSet": {},
      "id": "string",
      "teamsApp": {},
      "teamsAppDefinition": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `consentedPermissionSet` | object | Resource-specific permissions consented for the installation, when present. |
| `id` | string | Unique identifier for the Teams app installation in the chat. |
| `teamsApp` | object | Teams app associated with the installation when expanded. |
| `teamsAppDefinition` | object | Teams app definition associated with the installation when expanded. |

## Native endpoint

Through the native Microsoft Teams API, this operation is `GET /v1.0/chats/:chatId/installedApps` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chat-installed-apps.md) for the provider-specific parameters and requirements.

