# <img src="https://images.mindcloud.co/apps/icons/code-readr_1774555962515.png" alt="CodeREADr logo" width="28" height="28"> CodeREADr: Universal API

Manage CodeREADr barcode-scanning resources including users, services, databases, questions, and scans through the official Developer API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/codeREADr/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.codereadr.com
- **Vendor API docs:** https://secure.codereadr.com/apidocs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Limits](actions/retrieve-limits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/retrieve-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Upsert Database Values](actions/bulk-upsert-database-values.md) | update | Adds or updates multiple database values in CodeREADr. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Database](actions/clear-database.md) | update | Clears all values from a validation database in CodeREADr. |
| [Create Database](actions/create-database.md) | create | Creates a new validation database in CodeREADr. |
| [Delete Database](actions/delete-database.md) | delete | Deletes an existing validation database from CodeREADr. |
| [Delete Database Value](actions/delete-database-value.md) | delete | Deletes a database value from CodeREADr. |
| [List Database Values](actions/list-database-values.md) | read | Retrieves values from a validation database in CodeREADr. |
| [List Databases](actions/list-databases.md) | read | Retrieves validation databases from your CodeREADr account. |
| [Update Database](actions/update-database.md) | update | Updates an existing validation database in CodeREADr. |
| [Upsert Database Value](actions/upsert-database-value.md) | update | Adds or updates a database value in CodeREADr. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Create Question](actions/create-question.md) | create | Creates a new data collection question in CodeREADr. |
| [List Questions](actions/list-questions.md) | read | Retrieves data collection questions from CodeREADr. |

### Scan

| Action | Operation | Description |
| --- | --- | --- |
| [List Scans](actions/list-scans.md) | read | Retrieves barcode scan records from CodeREADr. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Add Question to Service](actions/add-question-to-service.md) | update | Adds a question to a scanning service in CodeREADr. |
| [Authorize User for Service](actions/authorize-user-for-service.md) | update | Authorizes an app user for a scanning service in CodeREADr. |
| [Create Service](actions/create-service.md) | create | Creates a new scanning service in CodeREADr. |
| [Delete Service](actions/delete-service.md) | delete | Deletes an existing scanning service from CodeREADr. |
| [List Services](actions/list-services.md) | read | Retrieves barcode scanning services from CodeREADr. |
| [Revoke User from Service](actions/revoke-user-from-service.md) | update | Revokes an app user's access to a scanning service in CodeREADr. |
| [Update Service](actions/update-service.md) | update | Updates an existing scanning service in CodeREADr. |

### Unknown Object

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Limits](actions/retrieve-limits.md) | read | Retrieves API usage limits from CodeREADr. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new app user in CodeREADr. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing app user from CodeREADr. |
| [List Users](actions/list-users.md) | read | Retrieves authorized app users from CodeREADr. |
| [Update User](actions/update-user.md) | update | Updates an existing app user in CodeREADr. |

