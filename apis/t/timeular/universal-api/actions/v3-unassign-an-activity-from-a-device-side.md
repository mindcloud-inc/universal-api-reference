# Timeular: V3 Unassign an Activity from a Device Side

Removes an activity from a device side in the Timeular v3 API.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v3-unassign-an-activity-from-a-device-side/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v3-unassign-an-activity-from-a-device-side/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "string",
    "deviceSideId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v3-unassign-an-activity-from-a-device-side/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "string",
      "deviceSideId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes |  |
| `deviceSideId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "deviceSide": "string",
      "id": "string",
      "integration": "string",
      "name": "Ava Chen",
      "spaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `deviceSide` | string |  |
| `id` | string |  |
| `integration` | string |  |
| `name` | string |  |
| `spaceId` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `DELETE /api/v3/activities/:activityId/device-side/:deviceSideId` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/v3-unassign-an-activity-from-a-device-side.md) for the provider-specific parameters and requirements.

