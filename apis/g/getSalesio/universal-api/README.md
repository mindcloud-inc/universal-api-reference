# <img src="https://images.mindcloud.co/apps/icons/get-salesio_1776778230230.png" alt="GetSales.io logo" width="28" height="28"> GetSales.io: Universal API

GetSales.io is a sales engagement platform for managing contacts, lists, automations, sender profiles, and inbox messaging through its public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/getSalesio/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getsales.io
- **Vendor API docs:** https://api.getsales.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getSalesio/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Automation](actions/add-contact-to-automation.md) | update |  |
| [Cancel Contact From All Automations](actions/cancel-contact-from-all-automations.md) | update |  |
| [Cancel Contact From Automations](actions/cancel-contact-from-automations.md) | update |  |
| [List Automations](actions/list-automations.md) | read |  |
| [Start Automation](actions/start-automation.md) | update |  |
| [Stop Automation](actions/stop-automation.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add New Contact To Automation](actions/add-new-contact-to-automation.md) | create |  |
| [Create Contacts](actions/create-contacts.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Find Contact](actions/find-contact.md) | read |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/search-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |
| [Create Or Update Contact](actions/upsert-contact.md) | create |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Emails](actions/list-emails.md) | read |  |
| [Send Email](actions/send-email.md) | create |  |

### Linkedin Message

| Action | Operation | Description |
| --- | --- | --- |
| [List LinkedIn Messages](actions/list-linked-in-messages.md) | read |  |
| [Send LinkedIn Message](actions/send-linked-in-message.md) | create |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Get List](actions/get-list.md) | read |  |
| [List Lists](actions/list-lists.md) | read |  |

### Sender Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Sender Profile With GoLogin](actions/connect-sender-profile-with-go-login.md) | update |  |
| [Create Sender Profile](actions/create-sender-profile.md) | create |  |
| [Get Sender Profile](actions/get-sender-profile.md) | read |  |
| [List Sender Profiles](actions/list-sender-profiles.md) | read |  |

