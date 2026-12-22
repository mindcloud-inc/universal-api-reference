# <img src="https://images.mindcloud.co/apps/icons/microsoft-exchange-2019-present_1776206436040.png" alt="Microsoft Exchange logo" width="28" height="28"> Microsoft Exchange: Universal API

Connect to Microsoft Exchange mail through Microsoft Graph.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftExchange/latest
- **Category:** Communication / Email Communications
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview?view=graph-rest-1.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List User Folders](actions/list-user-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftExchange/actions/list-user-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userIdOrPrincipalName": "user@company.com or Entra user id"
  }
}'
```

## Actions (26)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Authorize Application](actions/authorize-application.md) | read |  |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Add File Attachment to Message](actions/add-file-attachment-to-message.md) | create | Creates a file attachment on a message in Microsoft Exchange. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Child Mail Folders](actions/list-child-mail-folders.md) | read | Retrieves child mail folders from Microsoft Exchange. |
| [List Mail Folders](actions/list-mail-folders.md) | read | Retrieves mail folders from Microsoft Exchange. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Folder Name](actions/get-user-folder-name.md) | read | Finds messages in a user's mailbox. |
| [List User Folders](actions/list-user-folders.md) | read | Finds messages in a user's mailbox. |
| [List User Messages in Folder](actions/list-user-messages-in-folder.md) | read | Finds messages in a user's mail folder in Microsoft Exchange. |
| [List User Messages in Mailbox](actions/list-user-messages-in-mailbox.md) | read | Finds messages in a user's mailbox. |

### Message Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Attachment](actions/get-message-attachment.md) | read | Retrieves a message attachment from Microsoft Exchange. |
| [Get User Message Attachment](actions/get-user-message-attachment.md) | read | Retrieves an attachment from a message in a user's mailbox. |
| [List Message Attachments](actions/list-message-attachments.md) | read | Retrieves attachments for a message from Microsoft Exchange. |
| [List User Message Attachments](actions/list-user-message-attachments.md) | read | Finds the attachments on a message in a user's mailbox. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Message](actions/create-draft-message.md) | create | Creates a draft message in Microsoft Exchange. |
| [Create Forward Draft](actions/create-forward-draft.md) | create | Creates a draft forward of a message in Microsoft Exchange, without sending it. Use Update Draft Message to change recipients, CC, subject,… |
| [Create Reply Draft](actions/create-reply-draft.md) | create | Creates a draft reply to a message in Microsoft Exchange, without sending it. The draft is pre-addressed to the original sender. Use Update… |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from Microsoft Exchange. |
| [Forward Message](actions/forward-message.md) | create | Forwards a message from Microsoft Exchange. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Microsoft Exchange. |
| [List Inbox Messages](actions/list-inbox-messages.md) | read | Finds inbox messages in Microsoft Exchange by newest first. |
| [List Messages in Folder](actions/list-messages-in-folder.md) | read | Finds messages in a mail folder in Microsoft Exchange. |
| [Move Message](actions/move-message.md) | update | Moves a message to another folder in Microsoft Exchange. |
| [Reply All to Message](actions/reply-all-to-message.md) | create | Replies to all recipients of a message in Microsoft Exchange. |
| [Reply to Message](actions/reply-to-message.md) | create | Replies to a message in Microsoft Exchange. |
| [Send Draft Message](actions/send-draft-message.md) | update | Sends a draft message in Microsoft Exchange. |
| [Send Mail](actions/send-mail.md) | create | Sends an email from Microsoft Exchange. |
| [Update Draft Message](actions/update-draft-message.md) | update | Updates an existing draft message in Microsoft Exchange. |

