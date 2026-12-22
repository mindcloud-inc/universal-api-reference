# Pushbullet: List Devices

Retrieves devices from your Pushbullet account.

```
POST https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/list-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pushbullet `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/list-devices/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/list-devices/run', {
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
      "active": true,
      "created": 1,
      "iden": "string",
      "manufacturer": "string",
      "model": "string",
      "modified": 1,
      "nickname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `created` | number |  |
| `iden` | string |  |
| `manufacturer` | string |  |
| `model` | string |  |
| `modified` | number |  |
| `nickname` | string |  |

## Native endpoint

Through the native Pushbullet API, this operation is `GET /devices` (base URL `https://api.pushbullet.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-devices.md) for the provider-specific parameters and requirements.

