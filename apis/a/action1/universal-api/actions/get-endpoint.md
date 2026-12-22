# Action1: Get Endpoint

Retrieves a managed endpoint from Action1 by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-endpoint/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-endpoint/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string",
    "endpointId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-endpoint/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "endpointId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Provide an organization ID. |
| `endpointId` | string | yes | Provide an endpoint ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AD_organization_unit": "string",
      "AD_security_groups": "string",
      "address": "string",
      "agent_install_date": "string",
      "agent_version": "string",
      "architecture": "string",
      "comment": "string",
      "CPU_model": "string",
      "CPU_name": "Ava Chen",
      "CPU_size": "string",
      "custom": "string",
      "device_name": "Ava Chen",
      "disk": "string",
      "id": "string",
      "last_boot_time": "string",
      "last_seen": "string",
      "MAC": "string",
      "manufacturer": "string",
      "missing_updates": "string",
      "name": "Ava Chen",
      "NIC": "string",
      "online_status": "string",
      "organization_id": "string",
      "OS": "string",
      "platform": "string",
      "RAM": "string",
      "reboot_required": "string",
      "self": "string",
      "serial": "string",
      "status": "string",
      "subscription_status": "string",
      "type": "string",
      "update_status": "string",
      "user": "string",
      "video": "string",
      "vulnerabilities": "string",
      "vulnerability_status": "string",
      "WiFi": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AD_organization_unit` | string |  |
| `AD_security_groups` | string |  |
| `address` | string |  |
| `agent_install_date` | string |  |
| `agent_version` | string |  |
| `architecture` | string |  |
| `comment` | string |  |
| `CPU_model` | string |  |
| `CPU_name` | string |  |
| `CPU_size` | string |  |
| `custom` | string |  |
| `device_name` | string |  |
| `disk` | string |  |
| `id` | string |  |
| `last_boot_time` | string |  |
| `last_seen` | string |  |
| `MAC` | string |  |
| `manufacturer` | string |  |
| `missing_updates` | string |  |
| `name` | string |  |
| `NIC` | string |  |
| `online_status` | string |  |
| `organization_id` | string |  |
| `OS` | string |  |
| `platform` | string |  |
| `RAM` | string |  |
| `reboot_required` | string |  |
| `self` | string |  |
| `serial` | string |  |
| `status` | string |  |
| `subscription_status` | string |  |
| `type` | string |  |
| `update_status` | string |  |
| `user` | string |  |
| `video` | string |  |
| `vulnerabilities` | string |  |
| `vulnerability_status` | string |  |
| `WiFi` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /endpoints/managed/:orgId/:endpointId` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-endpoint.md) for the provider-specific parameters and requirements.

