# MQTT: List MQTT Roles

Retrieves MQTT roles from HiveMQ Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-mqtt-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MQTT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-mqtt-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-mqtt-roles/run', {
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
      "roles": [
        {
          "roleInfo": {
            "description": "string",
            "id": "string",
            "name": "Ava Chen"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `roles[].roleInfo.description` | string |  |
| `roles[].roleInfo.id` | string |  |
| `roles[].roleInfo.name` | string |  |

## Native endpoint

Through the native MQTT API, this operation is `GET /mqtt/roles` (base URL `https://api.a03.euc1.aws.hivemq.cloud/api/v2/orgs/q1zjbn/clusters/8a3176f6-5ba5-46f8-a7be-09c8032cefcd`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mqtt-roles.md) for the provider-specific parameters and requirements.

