# <img src="https://images.mindcloud.co/apps/icons/fivetran_1776256403572.png" alt="Fivetran logo" width="28" height="28"> Fivetran: Universal API

Fivetran is a managed data movement platform for programmatically managing accounts, destinations, connections, schemas, transformations, webhooks, and operational sync workflows through the Fivetran REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fivetran/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fivetran.com/
- **Vendor API docs:** https://fivetran.com/docs/rest-api/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connect Card](actions/create-connect-card.md) | create | Creates a Connect Card for a connection in Fivetran. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Source Table Columns Config](actions/get-source-table-columns-config.md) | read | Retrieves source table column configuration from Fivetran. |
| [Update Connection Column Config](actions/update-connection-column-config.md) | update | Updates column configuration for a connection schema in Fivetran. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connection](actions/create-connection.md) | create | Creates a new connection in your Fivetran account. |
| [Get Connection](actions/get-connection.md) | read | Retrieves a connection from your Fivetran account. |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from your Fivetran account. |
| [List Group Connections](actions/list-group-connections.md) | read | Retrieves connections for a group in Fivetran. |
| [Re-sync Connection](actions/resync-connection.md) | update | Starts a re-sync for a connection in Fivetran. |
| [Run Connection Setup Tests](actions/run-connection-setup-tests.md) | update | Runs setup tests for a connection in Fivetran. |
| [Sync Connection](actions/sync-connection.md) | update | Starts a sync for a connection in Fivetran. |
| [Update Connection](actions/update-connection.md) | update | Updates an existing connection in your Fivetran account. |

### Connectors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connector Type Metadata](actions/get-connector-type-metadata.md) | read | Retrieves metadata for a connector type in Fivetran. |
| [List Connector Types](actions/list-connector-types.md) | read | Retrieves available connector types from Fivetran. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection Schema Config](actions/get-connection-schema-config.md) | read | Retrieves schema configuration for a connection in Fivetran. |
| [Reload Connection Schema Config](actions/reload-connection-schema-config.md) | update | Reloads schema configuration for a connection in Fivetran. |
| [Re-sync Connection Table Data](actions/resync-connection-table-data.md) | update | Re-syncs table data for a connection in Fivetran. |
| [Set Up Connection Schema Config](actions/set-up-connection-schema-config.md) | create | Creates schema configuration for a connection in Fivetran. |
| [Update Connection Schema Config](actions/update-connection-schema-config.md) | update | Updates schema configuration for a connection in Fivetran. |
| [Update Connection Table Config](actions/update-connection-table-config.md) | update | Updates table configuration for a connection schema in Fivetran. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in your Fivetran account. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from your Fivetran account. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from your Fivetran account. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in your Fivetran account. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transformation Project](actions/get-transformation-project.md) | read | Retrieves a transformation project from your Fivetran account. |
| [List Transformation Projects](actions/list-transformation-projects.md) | read | Retrieves transformation projects from your Fivetran account. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Public SSH Key](actions/get-group-public-ssh-key.md) | read | Retrieves a group's public SSH key from Fivetran. |

### Sync States

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection State](actions/get-connection-state.md) | read | Retrieves sync state for a connection in Fivetran. |
| [Update Connection State](actions/update-connection-state.md) | update | Updates sync state for a connection in Fivetran. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account details for your Fivetran account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Users](actions/list-group-users.md) | read | Retrieves users for a group in Fivetran. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Destination](actions/create-destination.md) | create | Creates a new destination in your Fivetran account. |
| [Get Destination](actions/get-destination.md) | read | Retrieves a destination from your Fivetran account. |
| [List Destinations](actions/list-destinations.md) | read | Retrieves destinations from your Fivetran account. |
| [Run Destination Setup Tests](actions/run-destination-setup-tests.md) | update | Runs setup tests for a destination in Fivetran. |
| [Update Destination](actions/update-destination.md) | update | Updates an existing destination in your Fivetran account. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from your Fivetran account. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your Fivetran account. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transformation](actions/get-transformation.md) | read | Retrieves a transformation from your Fivetran account. |
| [List Transformations](actions/list-transformations.md) | read | Retrieves transformations from your Fivetran account. |
| [Run Transformation](actions/run-transformation.md) | update | Runs a transformation in your Fivetran account. |

