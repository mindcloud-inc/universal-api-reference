# MQTT: List Permissions By Role

Retrieves permissions for an MQTT role in HiveMQ Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-permissions-by-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MQTT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-permissions-by-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roleIdOrName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-permissions-by-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roleIdOrName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roleIdOrName` | string | yes | Role id or role name |

## Response

```json
{
  "success": true,
  "data": [
    {
      "permissions": [
        {
          "permissionInfo": {
            "applyTo": "string",
            "description": "string",
            "id": "string",
            "name": "Ava Chen",
            "publishAllowed": true,
            "subscribeAllowed": true,
            "topic": "string"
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
| `permissions[].permissionInfo.applyTo` | string |  |
| `permissions[].permissionInfo.description` | string |  |
| `permissions[].permissionInfo.id` | string |  |
| `permissions[].permissionInfo.name` | string |  |
| `permissions[].permissionInfo.publishAllowed` | boolean |  |
| `permissions[].permissionInfo.subscribeAllowed` | boolean |  |
| `permissions[].permissionInfo.topic` | string |  |

## Native endpoint

Through the native MQTT API, this operation is `GET /mqtt/roles/:roleIdOrName/permissions` (base URL `https://api.a03.euc1.aws.hivemq.cloud/api/v2/orgs/q1zjbn/clusters/8a3176f6-5ba5-46f8-a7be-09c8032cefcd`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-permissions-by-role.md) for the provider-specific parameters and requirements.

