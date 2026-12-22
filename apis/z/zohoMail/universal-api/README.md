# <img src="https://images.mindcloud.co/apps/icons/zoho-mail_1773235889064.png" alt="Zoho Mail logo" width="28" height="28"> Zoho Mail: Universal API

Send, receive, and organize business email conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoMail/latest
- **Category:** Communication / Email Communications
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/mail/
- **Vendor API docs:** https://www.zoho.com/mail/help/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoMail/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Emails](actions/list-emails.md) | read | Retrieves email messages from Zoho Mail. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Labels To Emails](actions/apply-labels-to-emails.md) | update | Applies labels to emails in Zoho Mail. |
| [Archive Emails](actions/archive-emails.md) | update | Archives email messages in Zoho Mail. |
| [Delete Email](actions/delete-email.md) | delete | Deletes an email from Zoho Mail. |
| [Download Attachment](actions/download-attachment.md) | read | Retrieves attachment content from Zoho Mail. |
| [Flag Emails](actions/flag-emails.md) | update | Flags email messages in Zoho Mail. |
| [Get Attachment Info](actions/get-attachment-info.md) | read | Retrieves attachment info from Zoho Mail. |
| [Get Email Content](actions/get-email-content.md) | read | Retrieves email content from Zoho Mail. |
| [Get Email Metadata](actions/get-email-metadata.md) | read | Retrieves email metadata from Zoho Mail. |
| [Mark Emails Read](actions/mark-emails-read.md) | update | Marks emails as read in Zoho Mail. |
| [Mark Emails Unread](actions/mark-emails-unread.md) | update | Marks emails as unread in Zoho Mail. |
| [Move Emails](actions/move-emails.md) | update | Moves emails to a folder in Zoho Mail. |
| [Reply To Email](actions/reply-to-email.md) | create | Replies to an email in Zoho Mail. |
| [Save Draft](actions/save-draft.md) | create | Creates a draft email in Zoho Mail. |
| [Search Emails](actions/search-emails.md) | read | Finds emails in Zoho Mail by search parameters. |
| [Send Email](actions/send-email.md) | create | Sends an email through Zoho Mail. |

### Mail Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from Zoho Mail. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves all mail accounts from Zoho Mail. |

### Mail Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Zoho Mail. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from Zoho Mail. |
| [List Folders](actions/list-folders.md) | read | Retrieves all folders from Zoho Mail. |

### Mail Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Zoho Mail. |
| [List Labels](actions/list-labels.md) | read | Retrieves all labels from Zoho Mail. |

