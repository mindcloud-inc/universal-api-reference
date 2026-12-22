# <img src="https://images.mindcloud.co/apps/icons/mailslurp-icon_1775680236476.png" alt="MailSlurp Email Plugin logo" width="28" height="28"> MailSlurp Email Plugin: Universal API

MailSlurp email and inbox automation for creating inboxes, sending and inspecting emails, managing contacts, attachments, templates, webhooks, and wait-for email workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailSlurpEmailPlugin/latest
- **Category:** Communication / Email Communications
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailslurp.com
- **Vendor API docs:** https://docs.mailslurp.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Inboxes](actions/list-inboxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/list-inboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [List Attachments](actions/list-attachments.md) | read | Retrieves attachments from your MailSlurp account. |
| [Upload Attachment](actions/upload-attachment.md) | create | Uploads an attachment to your MailSlurp account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in MailSlurp. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your MailSlurp account. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Check If Email Can Send](actions/check-if-email-can-send.md) | read | Checks whether MailSlurp can send an email. |
| [Delete Email](actions/delete-email.md) | delete | Deletes an existing email from MailSlurp. |
| [Forward Email](actions/forward-email.md) | create | Forwards an existing email from MailSlurp. |
| [Get Email](actions/get-email.md) | read | Retrieves a hydrated email from MailSlurp. |
| [Get Email Codes](actions/get-email-codes.md) | read | Extracts verification codes from an email in MailSlurp. |
| [Get Email Content Match](actions/get-email-content-match.md) | read | Finds regex matches in a MailSlurp email body. |
| [List Emails](actions/list-emails.md) | read | Retrieves emails across all MailSlurp inboxes. |
| [Mark Email Read State](actions/mark-email-read-state.md) | update | Updates an email's read state in MailSlurp. |
| [Reply To Email](actions/reply-to-email.md) | create | Replies to an email in MailSlurp. |
| [Search Emails](actions/search-emails.md) | read | Finds emails in MailSlurp by search criteria. |
| [Send Email And Confirm](actions/send-email-and-confirm.md) | create | Sends an email from MailSlurp and returns the confirmation. |
| [Send Email From Inbox](actions/send-email-from-inbox.md) | create | Sends an email from an inbox in MailSlurp. |
| [Send Email With Queue](actions/send-email-with-queue.md) | create | Sends an email from MailSlurp using the sending queue. |
| [Send Test Email](actions/send-test-email.md) | create | Sends a test email to an inbox in MailSlurp. |
| [Wait For Latest Email](actions/wait-for-latest-email.md) | read | Retrieves the latest email from MailSlurp, waiting if needed. |
| [Wait For Matching Emails](actions/wait-for-matching-emails.md) | read | Waits for MailSlurp emails that match the given filters. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in MailSlurp. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from your MailSlurp account. |

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox With Defaults](actions/create-inbox-with-defaults.md) | create | Creates a new inbox in MailSlurp with default settings. |
| [Create Inbox With Options](actions/create-inbox-with-options.md) | create | Creates a new inbox in MailSlurp with custom options. |
| [Delete Inbox](actions/delete-inbox.md) | delete | Deletes an existing inbox from MailSlurp. |
| [Get Inbox](actions/get-inbox.md) | read | Retrieves an inbox and its details from MailSlurp. |
| [List Inboxes](actions/list-inboxes.md) | read | Retrieves inboxes and email addresses from MailSlurp. |
| [Search Inboxes](actions/search-inboxes.md) | read | Finds inboxes in MailSlurp by search criteria. |
| [Update Inbox](actions/update-inbox.md) | update | Updates an existing inbox in MailSlurp. |

### Scheduled Job

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email With Schedule](actions/send-email-with-schedule.md) | create | Schedules an email to send from MailSlurp. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in MailSlurp. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from your MailSlurp account. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from your MailSlurp account. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in MailSlurp. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your MailSlurp account. |

