# MQTT Universal API Examples

These examples use the MindCloud API key and MQTT connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List MQTT Roles

Retrieves MQTT roles from HiveMQ Cloud.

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

Example response:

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

See the full [List MQTT Roles action reference](actions/list-mqtt-roles.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mQTT/latest/actions/list-mqtt-roles).

## Attach Permission To Role

Updates an MQTT role in HiveMQ Cloud by attaching a permission.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/attach-permission-to-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "permissionId": 1,
    "roleId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/attach-permission-to-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "permissionId": 1,
      "roleId": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Attach Permission To Role action reference](actions/attach-permission-to-role.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mQTT/latest/actions/attach-permission-to-role).
