# <img src="https://images.mindcloud.co/apps/icons/rocketadmin_1774990306728.png" alt="Rocketadmin logo" width="28" height="28"> Rocketadmin: Universal API

Rocketadmin is an AI-powered admin panel for databases with REST API access for users, connections, tables, rows, filters, logs, and saved queries.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rocketadmin/latest
- **Category:** IT Operations / Database
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rocketadmin.com
- **Vendor API docs:** https://docs.rocketadmin.com/api-reference/rocketadmin

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Key](actions/check-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/check-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Key](actions/check-api-key.md) | read |  |
| [Create API Key](actions/create-api-key.md) | create |  |
| [Delete API Key](actions/delete-api-key.md) | delete |  |
| [Get API Key](actions/get-api-key.md) | read |  |
| [List API Keys](actions/list-api-keys.md) | read |  |

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Connection Logs](actions/list-connection-logs.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Company](actions/get-current-company.md) | read |  |
| [Get Current Company Full Info](actions/get-current-company-full-info.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection](actions/get-connection.md) | read |  |
| [Get Connection Properties](actions/get-connection-properties.md) | read |  |
| [List Connections](actions/list-connections.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Connection Groups](actions/list-connection-groups.md) | read |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Add Table Row](actions/add-table-row.md) | create |  |
| [Delete Table Row](actions/delete-table-row.md) | delete |  |
| [Delete Table Rows](actions/delete-table-rows.md) | delete |  |
| [Get Table Row By Primary Key](actions/get-table-row-by-primary-key.md) | read |  |
| [List Table Rows](actions/list-table-rows.md) | read |  |
| [Search Table Rows](actions/search-table-rows.md) | read |  |
| [Update Table Row](actions/update-table-row.md) | update |  |
| [Update Table Rows](actions/update-table-rows.md) | update |  |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Structure](actions/get-table-structure.md) | read |  |
| [List Connection Tables](actions/list-connection-tables.md) | read |  |
| [List Connection Tables V2](actions/list-connection-tables-v2.md) | read |  |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Filter](actions/get-table-filter.md) | read |  |
| [List Table Filters](actions/list-table-filters.md) | read |  |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [List Saved Queries](actions/list-saved-queries.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User Session Settings](actions/get-user-session-settings.md) | read |  |
| [List Company Users](actions/list-company-users.md) | read |  |
| [List Connection Users](actions/list-connection-users.md) | read |  |

