# <img src="https://images.mindcloud.co/apps/icons/recruit-512_1775165679902.png" alt="Zoho Recruit logo" width="28" height="28"> Zoho Recruit: Universal API

Manage candidates, job records, users, and recruiting data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoRecruit/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/recruit/
- **Vendor API docs:** https://www.zoho.com/recruit/developer-guide/apiv2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Modules](actions/list-modules.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-modules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attachment](actions/delete-attachment.md) | delete | Deletes an attachment from a Zoho Recruit record. |
| [Download Attachment](actions/download-attachment.md) | read | Retrieves an attachment from a Zoho Recruit record. |
| [Upload Attachment](actions/upload-attachment.md) | create | Uploads an attachment to a Zoho Recruit record. |

### Bulk Read Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Read Job Details](actions/get-bulk-read-job-details.md) | read | Retrieves bulk read job details from Zoho Recruit. |
| [Initiate Bulk Read Job](actions/initiate-bulk-read-job.md) | read | Initiates a bulk read job in Zoho Recruit. |

### Bulk Read Result

| Action | Operation | Description |
| --- | --- | --- |
| [Download Bulk Read Result](actions/download-bulk-read-result.md) | read | Downloads a bulk read result from Zoho Recruit. |

### Custom View

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Views](actions/list-custom-views.md) | read | Retrieves custom views from Zoho Recruit. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read | Retrieves field metadata from Zoho Recruit. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Module](actions/get-module.md) | read | Retrieves a module from Zoho Recruit. |
| [List Modules](actions/list-modules.md) | read | Retrieves all modules from Zoho Recruit. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notes](actions/create-notes.md) | create | Creates new notes in Zoho Recruit. |
| [Delete Note](actions/delete-note.md) | delete | Deletes a note from Zoho Recruit. |
| [List Notes](actions/list-notes.md) | read | Retrieves all notes from Zoho Recruit. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Records](actions/create-records.md) | create | Creates new records in a Zoho Recruit module. |
| [Delete Records](actions/delete-records.md) | delete | Deletes records from a Zoho Recruit module. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a Zoho Recruit module. |
| [List Records](actions/list-records.md) | read | Retrieves records from a Zoho Recruit module. |
| [Search Records](actions/search-records.md) | read | Finds records in Zoho Recruit by search criteria. |
| [Update Records](actions/update-records.md) | update | Updates records in a Zoho Recruit module. |
| [Upsert Records](actions/upsert-records.md) | create | Inserts or updates records in a Zoho Recruit module. |

### Related Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Related Records](actions/get-related-records.md) | read | Retrieves related records from Zoho Recruit. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags](actions/add-tags.md) | update | Adds tags to a Zoho Recruit record. |
| [Remove Tags](actions/remove-tags.md) | update | Removes tags from a Zoho Recruit record. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves all users from Zoho Recruit. |

