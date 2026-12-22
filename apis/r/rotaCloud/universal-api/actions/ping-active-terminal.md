# RotaCloud: Ping Active Terminal

Pings an active terminal in RotaCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/ping-active-terminal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/ping-active-terminal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "action": "string",
    "device": "string",
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/ping-active-terminal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "action": "string",
      "device": "string",
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | string | yes | Action payload for terminal ping. |
| `device` | string | yes | Device identifier for the ping. |
| `id` | number | yes | Active terminal ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "debug": true,
      "default_location": {},
      "deleted": true,
      "device": "string",
      "id": 1,
      "ip": "string",
      "location": {},
      "name": "Ava Chen",
      "platform": "string",
      "require_photo": true,
      "require_photo_breaks": true,
      "server_time": 1,
      "timezone": 1,
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `debug` | boolean |  |
| `default_location` | object |  |
| `deleted` | boolean |  |
| `device` | string |  |
| `id` | number |  |
| `ip` | string |  |
| `location` | object |  |
| `name` | string |  |
| `platform` | string |  |
| `require_photo` | boolean |  |
| `require_photo_breaks` | boolean |  |
| `server_time` | number |  |
| `timezone` | number |  |
| `version` | string |  |

## Native endpoint

Through the native RotaCloud API, this operation is `POST /v1/terminals_active/:id` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ping-active-terminal.md) for the provider-specific parameters and requirements.

