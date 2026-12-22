# myUplink: Get My Systems

Retrieves systems for the authenticated myUplink user.

```
POST https://connect.mindcloud.co/v2/universal/apps/myUplink/actions/get-my-systems/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a myUplink `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myUplink/actions/get-my-systems/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myUplink/actions/get-my-systems/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "devices": [
        {}
      ],
      "hasAlarm": true,
      "name": "Ava Chen",
      "securityLevel": "string",
      "systemId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string | System country. |
| `devices` | array<object> | Devices linked to the system. |
| `hasAlarm` | boolean | Whether the system currently has an active alarm. |
| `name` | string | System name. |
| `securityLevel` | string | User access level for the system. |
| `systemId` | string | System identifier. |

## Native endpoint

Through the native myUplink API, this operation is `GET /v2/systems/me` (base URL `https://api.myuplink.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-my-systems.md) for the provider-specific parameters and requirements.

