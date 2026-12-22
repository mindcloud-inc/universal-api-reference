# Revel Digital: List Devices



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-devices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "beacon": {},
      "deactivated": true,
      "device_type": {},
      "encrypted_registration_key": "string",
      "entered_service": "string",
      "group_id": "string",
      "group_name": "Ava Chen",
      "id": "string",
      "in_sync": true,
      "is_online": true,
      "language_code": "string",
      "last_service": "string",
      "last_update": "string",
      "location": {},
      "mac_address": "string",
      "name": "Ava Chen",
      "notes": "string",
      "ping_data": {},
      "registration_key": "string",
      "serial_number": "string",
      "service_level": "string",
      "tags": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `beacon` | object |  |
| `deactivated` | boolean |  |
| `device_type` | object |  |
| `encrypted_registration_key` | string |  |
| `entered_service` | string |  |
| `group_id` | string |  |
| `group_name` | string |  |
| `id` | string |  |
| `in_sync` | boolean |  |
| `is_online` | boolean |  |
| `language_code` | string |  |
| `last_service` | string |  |
| `last_update` | string |  |
| `location` | object |  |
| `mac_address` | string |  |
| `name` | string |  |
| `notes` | string |  |
| `ping_data` | object |  |
| `registration_key` | string |  |
| `serial_number` | string |  |
| `service_level` | string |  |
| `tags` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native Revel Digital API, this operation is `GET /devices` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-devices.md) for the provider-specific parameters and requirements.

