# Microsoft Teams: List Team Installed Apps

Retrieves installed apps for a Microsoft Teams team.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-team-installed-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Teams `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-team-installed-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-team-installed-apps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Microsoft Graph team ID. |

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
| `consentedPermissionSet` | object | Resource-specific permissions consented for the installed app. |
| `id` | string | Unique ID of the Teams app installation. |
| `teamsApp` | object | Related Teams app, when expanded. |
| `teamsAppDefinition` | object | Related Teams app definition, when expanded. |

## Native endpoint

Through the native Microsoft Teams API, this operation is `GET /v1.0/teams/:teamId/installedApps` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-team-installed-apps.md) for the provider-specific parameters and requirements.

