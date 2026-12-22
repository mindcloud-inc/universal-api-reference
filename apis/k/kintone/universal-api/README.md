# <img src="https://images.mindcloud.co/apps/icons/kintone_1773411250782.png" alt="Kintone logo" width="28" height="28"> Kintone: Universal API

Kintone: Build, manage, and automate custom business apps

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kintone/latest
- **Category:** IT Operations / Database
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kintone.com/
- **Vendor API docs:** https://kintone.dev/en/docs/kintone/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Apps](actions/list-apps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kintone/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Add Record](actions/add-record.md) | create | Creates a record in Kintone. |
| [Add Records](actions/add-records.md) | create | Creates records in Kintone. |
| [Delete Records](actions/delete-records.md) | delete | Deletes existing records from Kintone. |
| [Get Action Settings](actions/get-action-settings.md) | read | Retrieves action settings from Kintone. |
| [Get App](actions/get-app.md) | read | Retrieves an app from Kintone. |
| [Get App Permissions](actions/get-app-permissions.md) | read | Retrieves app permissions from Kintone. |
| [Get Form](actions/get-form.md) | read | Retrieves an app form from Kintone. |
| [Get Form Fields](actions/get-form-fields.md) | read | Retrieves app form fields from Kintone. |
| [Get Form Layout](actions/get-form-layout.md) | read | Retrieves an app form layout from Kintone. |
| [Get General Settings](actions/get-general-settings.md) | read | Retrieves general app settings from Kintone. |
| [Get Process Management Settings](actions/get-process-management-settings.md) | read | Retrieves process management settings from Kintone. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from Kintone. |
| [Get Views](actions/get-views.md) | read | Retrieves app views from Kintone. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from Kintone. |
| [List Records](actions/list-records.md) | read | Retrieves records from Kintone. |
| [Update Assignees](actions/update-assignees.md) | update | Updates record assignees in Kintone. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in Kintone. |
| [Update Records](actions/update-records.md) | update | Updates existing records in Kintone. |
| [Update Status](actions/update-status.md) | update | Updates a record status in Kintone. |
| [Update Statuses](actions/update-statuses.md) | update | Updates record statuses in Kintone. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create | Creates a comment on a Kintone record. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from a Kintone record. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a file from Kintone. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Kintone. |

