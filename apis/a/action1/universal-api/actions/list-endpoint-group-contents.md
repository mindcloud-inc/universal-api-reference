# Action1: List Endpoint Group Contents

Retrieves endpoint group contents from Action1 by group ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-endpoint-group-contents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-endpoint-group-contents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string",
    "groupId": "group-123"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-endpoint-group-contents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "groupId": "group-123"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Action1 organization ID. |
| `groupId` | string | yes | Endpoint group ID. Example: `group-123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AD_organization_unit": "string",
      "AD_security_groups": "string",
      "added_via": "string",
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
| `added_via` | string |  |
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

Through the native Action1 API, this operation is `GET /endpoints/groups/:orgId/:groupId/contents` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-endpoint-group-contents.md) for the provider-specific parameters and requirements.

