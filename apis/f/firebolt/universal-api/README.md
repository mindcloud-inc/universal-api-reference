# <img src="https://images.mindcloud.co/apps/icons/firebolt_1776877497331.png" alt="Firebolt logo" width="28" height="28"> Firebolt: Universal API

Run Firebolt queries and manage engines

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/firebolt/latest
- **Category:** Business Intelligence / Data Warehouse
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.firebolt.io/
- **Vendor API docs:** https://docs.firebolt.io/guides/developing-with-firebolt/using-the-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get System Engine URL](actions/get-system-engine-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/get-system-engine-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountName": "Ava Chen"
  }
}'
```

## Actions (39)

### Async Query Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Async Query Status](actions/check-async-query-status.md) | read | Retrieves asynchronous query status from Firebolt. |

### Async Sql Query

| Action | Operation | Description |
| --- | --- | --- |
| [Run Async SQL Query](actions/run-async-sql-query.md) | create | Creates an asynchronous SQL query in Firebolt. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [List Columns](actions/list-columns.md) | read | Retrieves columns from Firebolt. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a new database in Firebolt. |
| [List Databases](actions/list-databases.md) | read | Retrieves databases from Firebolt. |
| [Update Database](actions/update-database.md) | update | Updates an existing database in Firebolt. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Update Location](actions/update-location.md) | update | Updates an existing location in Firebolt. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Engine](actions/create-engine.md) | create | Creates a new engine in Firebolt. |
| [Describe Object](actions/describe-object.md) | read | Retrieves object details from Firebolt. |
| [Get Engine Metrics History](actions/get-engine-metrics-history.md) | read | Retrieves engine metrics history from Firebolt. |
| [Get Engine Query History](actions/get-engine-query-history.md) | read | Retrieves engine query history from Firebolt. |
| [Get Storage History](actions/get-storage-history.md) | read | Retrieves storage history from Firebolt. |
| [List Engines](actions/list-engines.md) | read | Retrieves engines from Firebolt. |
| [List Indexes](actions/list-indexes.md) | read | Retrieves indexes from Firebolt. |
| [List Running Queries](actions/list-running-queries.md) | read | Retrieves running queries from Firebolt. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from Firebolt. |
| [Recommend DDL](actions/recommend-ddl.md) | read | Retrieves DDL recommendations from Firebolt. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Copy From S3](actions/copy-from-s3.md) | create | Creates a copy-from-S3 operation in Firebolt. |
| [Copy To S3](actions/copy-to-s3.md) | create | Creates a copy-to-S3 operation in Firebolt. |
| [Delete Engine](actions/delete-engine.md) | delete | Deletes an existing engine from Firebolt. |
| [Delete Rows](actions/delete-rows.md) | delete | Deletes existing rows from Firebolt. |
| [Explain Query](actions/explain-query.md) | read | Retrieves a query plan from Firebolt. |
| [Insert Rows](actions/insert-rows.md) | create | Creates row inserts in Firebolt. |
| [Merge Rows](actions/merge-rows.md) | create | Creates row merges in Firebolt. |
| [Start Engine](actions/start-engine.md) | update | Starts an engine in Firebolt. |
| [Stop Engine](actions/stop-engine.md) | update | Stops an engine in Firebolt. |
| [Update Engine](actions/update-engine.md) | update | Updates an existing engine in Firebolt. |
| [Update Rows](actions/update-rows.md) | update | Updates existing rows in Firebolt. |
| [Vacuum Table](actions/vacuum-table.md) | update | Updates table storage in Firebolt with VACUUM. |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Query](actions/cancel-query.md) | delete | Deletes a running query from Firebolt. |
| [Firebolt Query Helper](actions/firebolt-query-helper.md) | read | Retrieves query results from Firebolt. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a new role in Firebolt. |
| [Grant Privileges](actions/grant-privileges.md) | create | Creates privilege grants in Firebolt. |

### Sql Query

| Action | Operation | Description |
| --- | --- | --- |
| [Run Sync SQL Query](actions/run-sync-sql-query.md) | read | Retrieves synchronous query results from Firebolt. |

### System Engine Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Engine URL](actions/get-system-engine-url.md) | read | Retrieves a system engine URL from Firebolt. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Firebolt. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Create View](actions/create-view.md) | create | Creates a new view in Firebolt. |
| [Delete View](actions/delete-view.md) | delete | Deletes an existing view from Firebolt. |
| [List Views](actions/list-views.md) | read | Retrieves views from Firebolt. |

