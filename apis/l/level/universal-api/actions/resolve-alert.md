# Level: Resolve Alert

Resolves an active alert in Level.

```
POST https://connect.mindcloud.co/v2/universal/apps/level/actions/resolve-alert/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Level `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/level/actions/resolve-alert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/level/actions/resolve-alert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the alert to resolve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "deviceHostname": "Ava Chen",
      "deviceId": "string",
      "id": "string",
      "isResolved": true,
      "name": "Ava Chen",
      "resolvedAt": "string",
      "severity": "string",
      "startedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `deviceHostname` | string |  |
| `deviceId` | string |  |
| `id` | string |  |
| `isResolved` | boolean |  |
| `name` | string |  |
| `resolvedAt` | string |  |
| `severity` | string |  |
| `startedAt` | string |  |

## Native endpoint

Through the native Level API, this operation is `POST /alerts/{id}/resolve` (base URL `https://api.level.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/resolve-alert.md) for the provider-specific parameters and requirements.

