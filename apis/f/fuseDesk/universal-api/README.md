# <img src="https://images.mindcloud.co/apps/icons/fuse-desk_1774977840447.png" alt="FuseDesk logo" width="28" height="28"> FuseDesk: Universal API

Manage support cases, emails, contacts, chats, and departments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fuseDesk/latest
- **Category:** Support / Ticketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fusedesk.com/
- **Vendor API docs:** https://www.fusedesk.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Active Departments](actions/list-active-departments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fuseDesk/actions/list-active-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Case

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Case Tag](actions/apply-case-tag.md) | update | Applies a tag to an existing FuseDesk case. |
| [Bulk Update Cases](actions/bulk-update-cases.md) | update | Updates multiple existing cases in FuseDesk. |
| [Create Case](actions/create-case.md) | create | Creates a new case in FuseDesk. |
| [Get Case](actions/get-case.md) | read | Retrieves a case and its history from FuseDesk. |
| [Remove Case Tag](actions/remove-case-tag.md) | update | Removes a tag from an existing FuseDesk case. |
| [Search Cases](actions/search-cases.md) | read | Finds cases in FuseDesk by matching search filters. |
| [Snooze Case](actions/snooze-case.md) | update | Snoozes an existing FuseDesk case until a later time. |
| [Update Case](actions/update-case.md) | update | Updates an existing case in FuseDesk. |

### Case Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Case Feedback](actions/disable-case-feedback.md) | update | Disables case feedback requests in FuseDesk. |
| [Enable Case Feedback](actions/enable-case-feedback.md) | update | Enables case feedback requests in FuseDesk. |
| [Get Case Feedback Data](actions/get-case-feedback-data.md) | read | Retrieves feedback data for an existing FuseDesk case. |
| [Request Case Feedback Now](actions/request-case-feedback-now.md) | update | Requests case feedback immediately in FuseDesk. |

### Case Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add Case Note](actions/add-case-note.md) | create | Creates a note on an existing FuseDesk case. |

### Case Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Reply to Case by Email](actions/reply-to-case-by-email.md) | create | Sends an email reply for an existing FuseDesk case. |

### Case Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Case Tag](actions/create-case-tag.md) | create | Creates a new case tag in FuseDesk. |
| [Delete Case Tag](actions/delete-case-tag.md) | delete | Archives an existing case tag in FuseDesk. |
| [List Case Tags](actions/list-case-tags.md) | read | Retrieves case tags from your FuseDesk account. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Close Chat](actions/close-chat.md) | update | Closes an existing chat in FuseDesk. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat and its message history from FuseDesk. |
| [List Chats](actions/list-chats.md) | read | Retrieves active chats from your FuseDesk account. |
| [Update Chat](actions/update-chat.md) | update | Updates an existing chat in FuseDesk. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in FuseDesk. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact record from FuseDesk. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in FuseDesk by matching search text. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in FuseDesk. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Department](actions/archive-department.md) | delete | Archives an existing department in FuseDesk. |
| [Create Department](actions/create-department.md) | create | Creates a new department in FuseDesk. |
| [Get Department](actions/get-department.md) | read | Retrieves a department record from FuseDesk. |
| [List Active Departments](actions/list-active-departments.md) | read | Retrieves active departments from your FuseDesk account. |
| [List All Departments](actions/list-all-departments.md) | read | Retrieves all departments from your FuseDesk account. |
| [List Archived Departments](actions/list-archived-departments.md) | read | Retrieves archived departments from your FuseDesk account. |
| [Restore Archived Department](actions/restore-archived-department.md) | update | Restores an archived department in FuseDesk. |
| [Update Department](actions/update-department.md) | update | Updates an existing department in FuseDesk. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email](actions/get-email.md) | read | Retrieves an email record from FuseDesk. |
| [Search Emails](actions/search-emails.md) | read | Finds emails in FuseDesk by matching search filters. |

### Rep

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rep](actions/get-rep.md) | read | Retrieves a rep profile from FuseDesk. |
| [List Reps](actions/list-reps.md) | read | Retrieves active and disabled reps from FuseDesk. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in FuseDesk. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from FuseDesk. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your FuseDesk account. |

