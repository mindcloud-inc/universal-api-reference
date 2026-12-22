# <img src="https://images.mindcloud.co/apps/icons/mail-up_1773675397728.png" alt="MailUp logo" width="28" height="28"> MailUp: Universal API

Manage MailUp lists, subscribers, campaigns, sends, and delivery reporting

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailUp/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailup.com/
- **Vendor API docs:** https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc/help

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authentication Details](actions/get-authentication-details.md) | read | Retrieves authenticated user and console details from MailUp. |
| [Get Authentication Info](actions/get-authentication-info.md) | read | Retrieves authenticated user and console info from MailUp. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-email.md) | create | Creates a new email message in MailUp. |
| [Get Email](actions/get-email.md) | read | Retrieves an email message from MailUp. |
| [Get Email Send History](actions/get-email-send-history.md) | read | Retrieves send history for a MailUp email. |
| [List Emails](actions/list-emails.md) | read | Retrieves email messages from a MailUp list. |
| [Send Email](actions/send-email.md) | create | Sends an email message to a MailUp list. |
| [Update Email](actions/update-email.md) | update | Updates an existing email message in MailUp. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in a MailUp list. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from a MailUp list. |

### Import

| Action | Operation | Description |
| --- | --- | --- |
| [Get Import](actions/get-import.md) | read | Retrieves an import job from MailUp. |
| [List Imports](actions/list-imports.md) | read | Retrieves existing import jobs from MailUp. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in MailUp. |
| [Get List](actions/get-list.md) | read | Retrieves a list from MailUp by list ID. |
| [List Lists](actions/list-lists.md) | read | Retrieves existing mailing lists from MailUp. |
| [Update List](actions/update-list.md) | update | Updates an existing list in MailUp. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Import Recipient](actions/import-recipient.md) | create | Imports a recipient into a MailUp list. |
| [Import Recipients](actions/import-recipients.md) | create | Imports recipients into a MailUp list. |
| [List Pending Recipients](actions/list-pending-recipients.md) | read | Retrieves pending recipients from a MailUp list. |
| [List Recipient Opt-ins](actions/list-recipient-opt-ins.md) | read | Retrieves recipient opt-in details from a MailUp list. |
| [List Subscribed Recipients](actions/list-subscribed-recipients.md) | read | Retrieves subscribed recipients from a MailUp list. |
| [List Unsubscribed Recipients](actions/list-unsubscribed-recipients.md) | read | Retrieves unsubscribed recipients from a MailUp list. |
| [Subscribe Recipient](actions/subscribe-recipient.md) | update | Subscribes a recipient to a MailUp list. |
| [Unsubscribe Recipient](actions/unsubscribe-recipient.md) | delete | Unsubscribes a recipient from a MailUp list. |

