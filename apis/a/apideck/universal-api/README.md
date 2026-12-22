# <img src="https://images.mindcloud.co/apps/icons/apideck_1776184625570.png" alt="Apideck logo" width="28" height="28"> Apideck: Universal API

Manage Apideck Vault consumers, connections, custom mappings, sessions, and logs through the official Vault API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/apideck/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.apideck.com
- **Vendor API docs:** https://developers.apideck.com/apis/vault/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all consumers](actions/consumersall.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apideck/actions/consumersall/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (33)

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get all consumer request logs](actions/logsall.md) | read | Retrieves consumer request logs from Apideck Vault. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get consent records](actions/connectionconsentsall.md) | read | Retrieves consent records from Apideck Vault. |
| [Update consent state](actions/connectionconsentupdate.md) | update | Updates a connection consent state in Apideck Vault. |
| [List connection custom mappings](actions/connectioncustommappingsall.md) | read | Retrieves connection custom mappings from Apideck Vault. |
| [Create connection](actions/connectionsadd.md) | create | Creates an authorized connection in Apideck Vault. |
| [Get all connections](actions/connectionsall.md) | read | Retrieves all connections from Apideck Vault. |
| [Authorize](actions/connectionsauthorize.md) | read | Starts an OAuth authorization flow in Apideck Vault. |
| [Callback](actions/connectionscallback.md) | read | Handles an OAuth callback in Apideck Vault. |
| [Delete connection](actions/connectionsdelete.md) | delete | Deletes an existing connection from Apideck Vault. |
| [Get resource settings](actions/connectionsettingsall.md) | read | Retrieves connection resource settings from Apideck Vault. |
| [Update settings](actions/connectionsettingsupdate.md) | update | Updates connection resource settings in Apideck Vault. |
| [Get resource example](actions/connectionsexample.md) | read | Retrieves a resource example from Apideck Vault. |
| [Import connection](actions/connectionsimport.md) | create | Imports an authorized connection into Apideck Vault. |
| [Get connection](actions/connectionsone.md) | read | Retrieves a connection from Apideck Vault. |
| [Revoke connection](actions/connectionsrevoke.md) | read | Starts a connection revoke flow in Apideck Vault. |
| [Get resource schema](actions/connectionsschema.md) | read | Retrieves a resource schema from Apideck Vault. |
| [Authorize Access Token](actions/connectionstoken.md) | create | Authorizes stored connection credentials in Apideck Vault. |
| [Update connection](actions/connectionsupdate.md) | update | Updates an existing connection in Apideck Vault. |
| [Create Callback State](actions/createcallbackstate.md) | create | Creates a callback state in Apideck Vault. |
| [Get resource custom fields](actions/customfieldsall.md) | read | Retrieves resource custom fields from Apideck Vault. |
| [Validate Connection State](actions/validateconnectionstate.md) | create | Validates a connection state in Apideck Vault. |

### Mappings

| Action | Operation | Description |
| --- | --- | --- |
| [Create custom mapping](actions/custommappingsadd.md) | create | Creates a new custom mapping in Apideck Vault. |
| [List custom mappings](actions/custommappingsall.md) | read | Retrieves custom mappings from Apideck Vault. |
| [Delete custom mapping](actions/custommappingsdelete.md) | delete | Deletes an existing custom mapping from Apideck Vault. |
| [Get custom mapping](actions/custommappingsone.md) | read | Retrieves a custom mapping from Apideck Vault. |
| [Update custom mapping](actions/custommappingsupdate.md) | update | Updates an existing custom mapping in Apideck Vault. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create session](actions/sessionscreate.md) | create | Creates a Hosted Vault session in Apideck. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Consumer request counts](actions/consumerrequestcountsall.md) | read | Retrieves consumer request counts from Apideck Vault. |
| [Create consumer](actions/consumersadd.md) | create | Creates a new consumer in Apideck Vault. |
| [Get all consumers](actions/consumersall.md) | read | Retrieves all consumers from Apideck Vault. |
| [Delete consumer](actions/consumersdelete.md) | delete | Deletes a consumer and all their connections from Apideck Vault. |
| [Get consumer](actions/consumersone.md) | read | Retrieves a consumer from Apideck Vault. |
| [Update consumer](actions/consumersupdate.md) | update | Updates an existing consumer in Apideck Vault. |

