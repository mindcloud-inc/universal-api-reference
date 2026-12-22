# <img src="https://images.mindcloud.co/apps/icons/net-hunt-crm_1773685063816.png" alt="NetHunt CRM logo" width="28" height="28"> NetHunt CRM: Universal API

CRM for Gmail and Google Workspace that lets teams manage leads, contacts, deals, and customer communication through the NetHunt CRM API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/netHuntCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nethunt.com
- **Vendor API docs:** https://nethunt.com/integration-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Request Credentials](actions/verify-request-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netHuntCRM/actions/verify-request-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Call Log

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record Call Log](actions/create-record-call-log.md) | create | Creates a record call log in NetHunt CRM. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record Comment](actions/create-record-comment.md) | create | Creates a record comment in NetHunt CRM. |
| [Find Recently Created Record Comments](actions/find-recently-created-record-comments.md) | read | Finds recently created record comments in NetHunt CRM. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Accessible Folders](actions/list-accessible-folders.md) | read | Retrieves accessible folders from NetHunt CRM. |
| [List Writable Folders](actions/list-writable-folders.md) | read | Retrieves writable folders from NetHunt CRM. |

### Folder Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder Fields](actions/list-folder-fields.md) | read | Retrieves folder fields from NetHunt CRM. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Gmail Thread to Record](actions/add-gmail-thread-to-record.md) | update | Adds a Gmail thread to a NetHunt CRM record. |
| [Create Record](actions/create-record.md) | create | Creates a new record in NetHunt CRM. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from NetHunt CRM. |
| [Find Recently Created Records](actions/find-recently-created-records.md) | read | Finds recently created records in NetHunt CRM. |
| [Find Recently Updated Records](actions/find-recently-updated-records.md) | read | Finds recently updated records in NetHunt CRM. |
| [Find Records](actions/find-records.md) | read | Finds records in NetHunt CRM by ID or query. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in NetHunt CRM. |

### Record Change

| Action | Operation | Description |
| --- | --- | --- |
| [Find Recent Record Changes](actions/find-recent-record-changes.md) | read | Finds recent record changes in NetHunt CRM. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Request Credentials](actions/verify-request-credentials.md) | read | Verifies request credentials for NetHunt CRM. |

