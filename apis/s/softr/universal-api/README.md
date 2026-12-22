# <img src="https://images.mindcloud.co/apps/icons/softr-logo-1_1773065706642.png" alt="Softr logo" width="28" height="28"> Softr: Universal API

Build portals, internal tools, dashboards, and business apps without code.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/softr/latest
- **Category:** IT Operations / Database
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.softr.io
- **Vendor API docs:** https://docs.softr.io/softr-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Databases](actions/list-databases.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/softr/actions/list-databases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Authentication Token

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Authentication Token](actions/validate-authentication-token.md) | read |  |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create |  |
| [Delete Database](actions/delete-database.md) | delete |  |
| [Get Database](actions/get-database.md) | read |  |
| [List Databases](actions/list-databases.md) | read |  |
| [Update Database](actions/update-database.md) | update |  |

### Magic Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate User Magic Link](actions/generate-user-magic-link.md) | create |  |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create |  |
| [Delete Record](actions/delete-record.md) | delete |  |
| [Get Record](actions/get-record.md) | read |  |
| [List Records](actions/list-records.md) | read |  |
| [Search Records](actions/search-records.md) | read |  |
| [Update Record](actions/update-record.md) | update |  |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create |  |
| [Delete Table](actions/delete-table.md) | delete |  |
| [Get Table](actions/get-table.md) | read |  |
| [List Tables](actions/list-tables.md) | read |  |
| [Update Table](actions/update-table.md) | update |  |

### Table Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Table Field](actions/add-table-field.md) | create |  |
| [Delete Table Field](actions/delete-table-field.md) | delete |  |
| [Get Table Field](actions/get-table-field.md) | read |  |
| [Update Table Field](actions/update-table-field.md) | update |  |

### Table View

| Action | Operation | Description |
| --- | --- | --- |
| [List Table Views](actions/list-table-views.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Sync Users](actions/sync-users.md) | update |  |

