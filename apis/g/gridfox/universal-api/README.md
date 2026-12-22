# <img src="https://images.mindcloud.co/apps/icons/gridfox_1775164864803.png" alt="Gridfox logo" width="28" height="28"> Gridfox: Universal API

Gridfox is a work management platform for replacing spreadsheets with custom tables, records, and project workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gridfox/latest
- **Category:** Productivity / Project Management
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gridfox.com
- **Vendor API docs:** https://api.gridfox.com/swagger/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tables](actions/list-tables.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gridfox/actions/list-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Record Audits](actions/list-record-audits.md) | read | Retrieves audit entries for a Gridfox record. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Field File](actions/delete-field-file.md) | delete | Deletes a file from a Gridfox record field. |
| [Download Field File](actions/download-field-file.md) | read | Downloads a file from a Gridfox record field. |
| [Upload Field Files](actions/upload-field-files.md) | update | Adds files to a file field in Gridfox. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Search User Groups](actions/search-user-groups.md) | read | Finds user groups in a Gridfox project. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Permissions](actions/get-permissions.md) | read | Retrieves a user's project permissions from Gridfox. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in a Gridfox table. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from a Gridfox table. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a Gridfox table. |
| [Search Records](actions/search-records.md) | read | Finds records in a Gridfox table. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in a Gridfox table. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [List Tables](actions/list-tables.md) | read | Retrieves tables in a Gridfox project. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User](actions/add-user.md) | create | Adds a user to a Gridfox project. |
| [Remove User](actions/remove-user.md) | delete | Removes a user from a Gridfox project. |
| [Update User Group](actions/update-user-group.md) | update | Updates a user's group in a Gridfox project. |

