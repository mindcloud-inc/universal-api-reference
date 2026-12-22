# <img src="https://images.mindcloud.co/apps/icons/bigin-256_1775165753307.png" alt="Bigin by Zoho CRM logo" width="28" height="28"> Bigin by Zoho CRM: Universal API

Manage contacts, companies, deals, notes, and activities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/biginByZohoCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bigin.com/
- **Vendor API docs:** https://www.bigin.com/developer/docs/apis/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/biginByZohoCRM/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [List Record Attachments](actions/list-record-attachments.md) | read | Retrieves attachments for a record in Bigin by Zoho CRM. |

### Deleted Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Deleted Records](actions/list-deleted-records.md) | read | Retrieves deleted records from a Bigin by Zoho CRM module. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read | Retrieves field metadata from a Bigin by Zoho CRM module. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [List Modules](actions/list-modules.md) | read | Retrieves module details from Bigin by Zoho CRM. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add Notes](actions/add-notes.md) | create | Creates standalone notes in Bigin by Zoho CRM. |
| [Add Record Notes](actions/add-record-notes.md) | create | Creates notes for a record in Bigin by Zoho CRM. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Bigin by Zoho CRM. |
| [List Record Notes](actions/list-record-notes.md) | read | Retrieves notes for a record in Bigin by Zoho CRM. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Records](actions/add-records.md) | create | Creates new records in a Bigin by Zoho CRM module. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from a Bigin by Zoho CRM module. |
| [Delete Records](actions/delete-records.md) | delete | Deletes existing records from a Bigin by Zoho CRM module. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a Bigin by Zoho CRM module. |
| [List Records](actions/list-records.md) | read | Retrieves records from a Bigin by Zoho CRM module. |
| [Run COQL Query](actions/run-coql-query.md) | read | Runs a COQL query in Bigin by Zoho CRM. |
| [Search Records](actions/search-records.md) | read | Finds records in Bigin by Zoho CRM by criteria, email, phone, or word. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in a Bigin by Zoho CRM module. |
| [Update Records](actions/update-records.md) | update | Updates existing records in a Bigin by Zoho CRM module. |
| [Upsert Records](actions/upsert-records.md) | create | Creates or updates records in a Bigin by Zoho CRM module. |

### Record Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Records](actions/count-records.md) | read | Counts records in a Bigin by Zoho CRM module. |

### Related Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Related Records](actions/list-related-records.md) | read | Retrieves related records for a Bigin by Zoho CRM record. |
| [Update Related Records](actions/update-related-records.md) | update | Updates related records for a Bigin by Zoho CRM record. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Bigin by Zoho CRM. |

