# Zoho Sprints: Get Workspace Settings

Retrieves workspace settings from Zoho Sprints.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/get-workspace-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Sprints `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/get-workspace-settings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/get-workspace-settings/run', {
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
| `teamId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adminzuid": "string",
      "currency": "string",
      "isAPIEnabled": 1,
      "onboardingInfo": {},
      "parallelSprints": true,
      "planName": "Ava Chen",
      "profileData": {},
      "status": "string",
      "strictScrum": true,
      "teamName": "Ava Chen",
      "timesheetSettings": {},
      "timezone": "string",
      "weekStart": 1,
      "zoid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminzuid` | string |  |
| `currency` | string |  |
| `isAPIEnabled` | number |  |
| `onboardingInfo` | object |  |
| `parallelSprints` | boolean |  |
| `planName` | string |  |
| `profileData` | object |  |
| `status` | string |  |
| `strictScrum` | boolean |  |
| `teamName` | string |  |
| `timesheetSettings` | object |  |
| `timezone` | string |  |
| `weekStart` | number |  |
| `zoid` | string |  |

## Native endpoint

Through the native Zoho Sprints API, this operation is `GET /team/:teamId/settings/` (base URL `https://sprintsapi.zoho.com/zsapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace-settings.md) for the provider-specific parameters and requirements.

