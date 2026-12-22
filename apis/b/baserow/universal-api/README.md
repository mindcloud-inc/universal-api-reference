# <img src="https://images.mindcloud.co/apps/icons/baserow_1773759899121.png" alt="Baserow logo" width="28" height="28"> Baserow: Universal API

Manage Baserow databases, tables, and rows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/baserow/latest
- **Category:** IT Operations / Database
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://baserow.io
- **Vendor API docs:** https://api.baserow.io/api/redoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Tables](actions/list-all-tables.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baserow/actions/list-all-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Password Field Authentication](actions/password-field-authentication.md) | read | Checks a Baserow row against a password field. |

### Database Token

| Action | Operation | Description |
| --- | --- | --- |
| [Check Database Token](actions/check-database-token.md) | read | Checks whether a Baserow API token is valid. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in Baserow. |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from a Baserow table. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file directly to Baserow. |
| [Upload File Via URL](actions/upload-file-via-url.md) | create | Uploads a file to Baserow from a URL. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Create Rows](actions/batch-create-rows.md) | create | Creates multiple rows in a Baserow table. |
| [Batch Delete Rows](actions/batch-delete-rows.md) | delete | Deletes multiple rows from a Baserow table. |
| [Batch Update Rows](actions/batch-update-rows.md) | update | Updates multiple rows in a Baserow table. |
| [Create Row](actions/create-row.md) | create | Creates a new row in Baserow. |
| [Delete Row](actions/delete-row.md) | delete | Deletes an existing row from Baserow. |
| [Get Row](actions/get-row.md) | read | Retrieves a row from Baserow. |
| [List Row Names](actions/list-row-names.md) | read | Retrieves primary row names from Baserow. |
| [List Rows](actions/list-rows.md) | read | Retrieves rows from a Baserow table. |
| [Move Row](actions/move-row.md) | update | Moves an existing row in a Baserow table. |
| [Update Row](actions/update-row.md) | update | Updates an existing row in Baserow. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [List All Tables](actions/list-all-tables.md) | read | Retrieves all accessible tables from Baserow. |

