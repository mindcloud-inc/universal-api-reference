# Timeular: V2 Removes the active status from the given Device

Removes active status from a device in the Timeular v2 API.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v2-removes-the-active-status-from-the-given-device/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v2-removes-the-active-status-from-the-given-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/v2-removes-the-active-status-from-the-given-device/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "disabled": true,
      "name": "Ava Chen",
      "serial": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `disabled` | boolean |  |
| `name` | string |  |
| `serial` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `DELETE /api/v2/devices/:deviceId/active` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/v2-removes-the-active-status-from-the-given-device.md) for the provider-specific parameters and requirements.

