# Microsoft Power BI: Get Dashboard in Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-dashboard-in-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-dashboard-in-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "dashboardId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-dashboard-in-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "dashboardId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The workspace ID. |
| `dashboardId` | string | yes | The dashboard ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "displayName": "Ava Chen",
      "embedUrl": "https://example.com",
      "id": "string",
      "isReadOnly": true,
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string | The app ID when the dashboard belongs to an app. |
| `displayName` | string | The dashboard display name. |
| `embedUrl` | string | The embed URL of the dashboard. |
| `id` | string | The dashboard ID. |
| `isReadOnly` | boolean | Whether the dashboard is read-only. |
| `webUrl` | string | The web URL of the dashboard. |

## Native endpoint

Through the native Microsoft Power BI API, this operation is `GET groups/[:groupId]/dashboards/[:dashboardId]` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dashboard-in-workspace.md) for the provider-specific parameters and requirements.

