# Solace PubSub+: Get Maintenance Activity

Retrieves a maintenance activity from Solace PubSub+.

```
POST https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-maintenance-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Solace PubSub+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-maintenance-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "maintenanceActivityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-maintenance-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "maintenanceActivityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `maintenanceActivityId` | string | yes | Maintenance activity identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "endTime": "2026-05-07T12:00:00.000Z",
      "environmentId": "string",
      "id": "string",
      "maintenanceType": "string",
      "maintenanceWindowId": "string",
      "orgId": "string",
      "resourceId": "string",
      "resourceName": "Ava Chen",
      "resourceType": "string",
      "scheduledEndTime": "2026-05-07T12:00:00.000Z",
      "scheduledStartTime": "2026-05-07T12:00:00.000Z",
      "startTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `endTime` | date |  |
| `environmentId` | string |  |
| `id` | string |  |
| `maintenanceType` | string |  |
| `maintenanceWindowId` | string |  |
| `orgId` | string |  |
| `resourceId` | string |  |
| `resourceName` | string |  |
| `resourceType` | string |  |
| `scheduledEndTime` | date |  |
| `scheduledStartTime` | date |  |
| `startTime` | date |  |

## Native endpoint

Through the native Solace PubSub+ API, this operation is `GET /api/v2/missionControl/maintenanceActivities/{maintenanceActivityId}` (base URL `https://api.solace.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-maintenance-activity.md) for the provider-specific parameters and requirements.

