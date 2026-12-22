# <img src="https://images.mindcloud.co/apps/icons/keap-fav_1772814343772.png" alt="Keap logo" width="28" height="28"> Keap: Universal API

Manage contacts, automate follow-ups, send campaigns, and close sales.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/keap/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://keap.com
- **Vendor API docs:** https://developer.keap.com/docs/restv2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keap/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company_id": "string"
  }
}'
```

## Actions (30)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [List Emails](actions/list-emails.md) | read |  |
| [Send Email](actions/send-email.md) | create |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read |  |
| [List Files](actions/list-files.md) | read |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Get Note](actions/get-note.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create |  |
| [Get Opportunity](actions/get-opportunity.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |
| [Update Opportunity](actions/update-opportunity.md) | update |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Tag To Contacts](actions/apply-tag-to-contacts.md) | update |  |
| [Create Tag](actions/create-tag.md) | create |  |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Remove Tags From Contacts](actions/remove-tags-from-contacts.md) | update |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

