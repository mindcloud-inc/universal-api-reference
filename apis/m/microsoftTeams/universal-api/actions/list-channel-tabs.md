# Microsoft Teams: List Channel Tabs

Retrieves channel tabs from Microsoft Teams.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-channel-tabs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Teams `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-channel-tabs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "channelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-channel-tabs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "channelId": "string"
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
| `channelId` | string | yes | Microsoft Graph channel ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "configuration": {},
      "displayName": "Ava Chen",
      "id": "string",
      "sortOrder": 1,
      "teamsApp": {},
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configuration` | object | Tab configuration settings. |
| `displayName` | string | Name of the tab. |
| `id` | string | Unique identifier for the Teams tab. |
| `sortOrder` | number | Position of the tab in the channel. |
| `teamsApp` | object | Teams app linked to the tab. |
| `webUrl` | string | Deep link URL of the tab. |

## Native endpoint

Through the native Microsoft Teams API, this operation is `GET /v1.0/teams/:teamId/channels/:channelId/tabs` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channel-tabs.md) for the provider-specific parameters and requirements.

