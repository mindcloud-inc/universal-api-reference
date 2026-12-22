# <img src="https://images.mindcloud.co/apps/icons/images-14_1775842884782.png" alt="MQTT logo" width="28" height="28"> MQTT: Universal API

Manage HiveMQ Cloud MQTT credentials, permissions, roles, clients, and cluster authentication settings through the HiveMQ Cloud REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mQTT/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hivemq.com/products-platforms/cloud/
- **Vendor API docs:** https://docs.hivemq.com/hivemq-cloud/rest-api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List MQTT Roles](actions/list-mqtt-roles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mQTT/actions/list-mqtt-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Broker Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broker Metrics](actions/get-broker-metrics.md) | read | Retrieves broker metrics from HiveMQ Cloud. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Certificate](actions/get-client-certificate.md) | read |  |
| [Get Client JWT Config](actions/get-client-jwt-config.md) | read |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Disconnect MQTT Client](actions/disconnect-mqtt-client.md) | delete | Disconnects an MQTT client from HiveMQ Cloud. |
| [Invalidate MQTT Client Session](actions/invalidate-mqtt-client-session.md) | delete | Invalidates an MQTT client session in HiveMQ Cloud. |
| [Search MQTT Clients](actions/search-mqtt-clients.md) | read | Finds MQTT clients in HiveMQ Cloud by query parameters. |

### Mqtt Client

| Action | Operation | Description |
| --- | --- | --- |
| [Get MQTT Client](actions/get-mqtt-client.md) | read | Retrieves MQTT client details from HiveMQ Cloud. |
| [Get MQTT Client Connection State](actions/get-mqtt-client-connection-state.md) | read | Retrieves an MQTT client's connection state from HiveMQ Cloud. |
| [List MQTT Client Subscriptions](actions/list-mqtt-client-subscriptions.md) | read | Retrieves subscriptions for an MQTT client in HiveMQ Cloud. |
| [List MQTT Clients](actions/list-mqtt-clients.md) | read | Retrieves MQTT clients from HiveMQ Cloud. |

### Mqtt Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Role To Credential](actions/attach-role-to-credential.md) | update | Updates an MQTT credential in HiveMQ Cloud by attaching a role. |
| [Create MQTT Credential](actions/create-mqtt-credential.md) | create | Creates a new MQTT credential in HiveMQ Cloud. |
| [Delete MQTT Credential](actions/delete-mqtt-credential.md) | delete | Deletes an MQTT credential from HiveMQ Cloud by username. |
| [Detach Role From Credential](actions/detach-role-from-credential.md) | update | Updates an MQTT credential in HiveMQ Cloud by detaching a role. |
| [Get MQTT Credential](actions/get-mqtt-credential.md) | read | Retrieves an MQTT credential from HiveMQ Cloud by username. |
| [List MQTT Credentials](actions/list-mqtt-credentials.md) | read | Retrieves MQTT credentials from HiveMQ Cloud. |

### Mqtt Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Create MQTT Permission](actions/create-mqtt-permission.md) | create | Creates a new MQTT permission in HiveMQ Cloud. |
| [Delete MQTT Permission](actions/delete-mqtt-permission.md) | delete | Deletes an existing MQTT permission from HiveMQ Cloud. |
| [List MQTT Permissions](actions/list-mqtt-permissions.md) | read | Retrieves MQTT permissions from HiveMQ Cloud. |
| [List Permissions By Role](actions/list-permissions-by-role.md) | read | Retrieves permissions for an MQTT role in HiveMQ Cloud. |
| [List Role Permissions](actions/list-role-permissions.md) | read | Retrieves MQTT role permissions from HiveMQ Cloud. |
| [Update MQTT Permission](actions/update-mqtt-permission.md) | update | Updates an existing MQTT permission in HiveMQ Cloud. |

### Mqtt Role

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Permission To Role](actions/attach-permission-to-role.md) | update | Updates an MQTT role in HiveMQ Cloud by attaching a permission. |
| [Create MQTT Role](actions/create-mqtt-role.md) | create | Creates a new MQTT role in HiveMQ Cloud. |
| [Delete MQTT Role](actions/delete-mqtt-role.md) | delete | Deletes an existing MQTT role from HiveMQ Cloud. |
| [Detach Permission From Role](actions/detach-permission-from-role.md) | update | Updates an MQTT role in HiveMQ Cloud by detaching a permission. |
| [List Credential Roles](actions/list-credential-roles.md) | read | Retrieves roles for an MQTT credential in HiveMQ Cloud. |
| [List MQTT Roles](actions/list-mqtt-roles.md) | read | Retrieves MQTT roles from HiveMQ Cloud. |
| [Update MQTT Role](actions/update-mqtt-role.md) | update | Updates an existing MQTT role in HiveMQ Cloud. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get ESE Global Role](actions/get-ese-global-role.md) | read |  |

