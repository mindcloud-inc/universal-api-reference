# <img src="https://images.mindcloud.co/apps/icons/microsoft-icon_1776116500237.png" alt="Microsoft 365 Outlook logo" width="28" height="28"> Microsoft 365 Outlook: Universal API

Access Microsoft 365 Outlook mail through Microsoft Graph, including messages, folders, attachments, replies, forwarding, and sending mail for the signed-in user.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoft365Outlook/latest
- **Category:** Communication / Email Communications
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/microsoft-365/outlook/email-and-calendar-software-microsoft-outlook
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/use-the-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Inbox Messages](actions/list-inbox-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Outlook/actions/list-inbox-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (19)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Add File Attachment to Message](actions/add-file-attachment-to-message.md) | create | Adds a file attachment to a message in Microsoft 365 Outlook. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Child Mail Folders](actions/list-child-mail-folders.md) | read | Retrieves child mail folders from Microsoft 365 Outlook. |
| [List Mail Folders](actions/list-mail-folders.md) | read | Retrieves mail folders from Microsoft 365 Outlook. |

### Message Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Attachment](actions/get-message-attachment.md) | read | Retrieves an attachment from Microsoft 365 Outlook. |
| [List Message Attachments](actions/list-message-attachments.md) | read | Retrieves attachments for a message from Microsoft 365 Outlook. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Message](actions/create-draft-message.md) | create | Creates a draft message in Microsoft 365 Outlook. |
| [Create Forward Draft](actions/create-forward-draft.md) | create | Creates a draft forward of a message in Microsoft 365 Outlook, without sending it. Use Update Draft Message to change recipients, CC,… |
| [Create Reply Draft](actions/create-reply-draft.md) | create | Creates a draft reply to a message in Microsoft 365 Outlook, without sending it. The draft is pre-addressed to the original sender. Use… |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from Microsoft 365 Outlook. |
| [Forward Message](actions/forward-message.md) | create | Forwards a message from Microsoft 365 Outlook. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Microsoft 365 Outlook. |
| [List Inbox Messages](actions/list-inbox-messages.md) | read | Retrieves inbox messages from Microsoft 365 Outlook. |
| [List Messages in Folder](actions/list-messages-in-folder.md) | read | Retrieves messages from a mail folder in Microsoft 365 Outlook. |
| [Move Message](actions/move-message.md) | update | Moves a message to another mail folder in Microsoft 365 Outlook. |
| [Reply All to Message](actions/reply-all-to-message.md) | create | Replies to all recipients of a message in Microsoft 365 Outlook. |
| [Reply to Message](actions/reply-to-message.md) | create | Replies to a message in Microsoft 365 Outlook. |
| [Send Draft Message](actions/send-draft-message.md) | update | Sends a draft message in Microsoft 365 Outlook. |
| [Send Mail](actions/send-mail.md) | create | Sends a new message from Microsoft 365 Outlook. |
| [Update Draft Message](actions/update-draft-message.md) | update | Updates an existing draft message in Microsoft 365 Outlook. |

