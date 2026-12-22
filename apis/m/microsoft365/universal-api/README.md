# <img src="https://images.mindcloud.co/apps/icons/microsoft-logo-256px_1773865938073.png" alt="Microsoft 365 logo" width="28" height="28"> Microsoft 365: Universal API

Access Microsoft 365 and Microsoft Graph data, including the signed-in user's profile and other Microsoft 365 resources, through delegated OAuth 2.0 connections.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoft365/latest
- **Actions:** 58
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/microsoft-365
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (58)

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from Microsoft 365. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Microsoft 365. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Microsoft 365. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Microsoft 365. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Microsoft 365. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Microsoft 365. |

### Drive Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shared Drive Item](actions/get-shared-drive-item.md) | read |  |

### Drive Items

| Action | Operation | Description |
| --- | --- | --- |
| [List My Drive Items](actions/list-my-drive-items.md) | read | Retrieves items in your drive from Microsoft 365. |

### Drives

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Drive](actions/get-my-drive.md) | read | Retrieves your drive from Microsoft 365. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Event](actions/accept-event.md) | update | Accepts an event in Microsoft 365. |
| [Create Event](actions/create-event.md) | create | Creates a new event in Microsoft 365. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an event from Microsoft 365. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Microsoft 365. |
| [List Calendar View](actions/list-calendar-view.md) | read | Retrieves calendar view events from Microsoft 365. |
| [List Events](actions/list-events.md) | read | Retrieves events from Microsoft 365. |
| [Update Event](actions/update-event.md) | update | Updates an event in Microsoft 365. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a file from Microsoft 365. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Microsoft 365. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in a Microsoft 365 drive. |
| [List Child Mail Folders](actions/list-child-mail-folders.md) | read | Retrieves child mail folders from Microsoft 365. |
| [List Folder Items](actions/list-folder-items.md) | read | Retrieves items in a folder from Microsoft 365. |
| [List Mail Folders](actions/list-mail-folders.md) | read | Retrieves mail folders from Microsoft 365. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Entra Group Users](actions/list-entra-group-users.md) | read | Retrieves Entra group members from Microsoft 365. |
| [List Entra Groups](actions/list-entra-groups.md) | read | Retrieves Entra groups from Microsoft 365. |

### Message Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Attachment](actions/get-message-attachment.md) | read | Retrieves a message attachment from Microsoft 365. |
| [List Message Attachments](actions/list-message-attachments.md) | read | Retrieves message attachments from Microsoft 365. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Message](actions/create-draft-message.md) | create | Creates a draft message in Microsoft 365. |
| [Delete Message](actions/delete-message.md) | delete | Deletes a message from Microsoft 365. |
| [Forward Message](actions/forward-message.md) | create | Forwards a message from Microsoft 365. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Microsoft 365. |
| [List Inbox Messages](actions/list-inbox-messages.md) | read | Retrieves inbox messages from Microsoft 365. |
| [List Messages in Folder](actions/list-messages-in-folder.md) | read | Retrieves messages in a mail folder from Microsoft 365. |
| [Move Message](actions/move-message.md) | update | Moves a message to another folder in Microsoft 365. |
| [Reply All to Message](actions/reply-all-to-message.md) | create | Replies to all recipients on a message in Microsoft 365. |
| [Reply to Message](actions/reply-to-message.md) | create | Replies to a message in Microsoft 365. |
| [Send Draft Message](actions/send-draft-message.md) | update | Sends a draft message from Microsoft 365. |
| [Send Mail](actions/send-mail.md) | create | Sends an email from Microsoft 365. |
| [Update Draft Message](actions/update-draft-message.md) | update | Updates a draft message in Microsoft 365. |

### Notebooks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notebook](actions/create-notebook.md) | create | Creates a new notebook in Microsoft 365. |
| [List Notebooks](actions/list-notebooks.md) | read | Retrieves notebooks from Microsoft 365. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves a OneNote page from Microsoft 365. |
| [List Pages](actions/list-pages.md) | read | Retrieves OneNote pages from Microsoft 365. |

### Range

| Action | Operation | Description |
| --- | --- | --- |
| [Update Range Values](actions/update-range-values.md) | update | Updates worksheet range values in Microsoft 365. |

### Sections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Section](actions/create-section.md) | create | Creates a new section in Microsoft 365. |
| [List Sections](actions/list-sections.md) | read | Retrieves OneNote sections from Microsoft 365. |

### Task Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Lists](actions/list-task-lists.md) | read | Retrieves task lists from Microsoft 365. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Microsoft 365. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from Microsoft 365. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Microsoft 365. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from a Microsoft 365 task list. |
| [Update Task](actions/update-task.md) | update | Updates a task in Microsoft 365. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves your Microsoft 365 profile. |
| [List Entra User Changes](actions/list-entra-user-changes.md) | read | Retrieves Entra user changes from Microsoft 365. |
| [List Entra Users](actions/list-entra-users.md) | read | Retrieves Entra users from Microsoft 365. |

### Workbook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workbook](actions/create-workbook.md) | create | Creates a workbook in Microsoft 365. |

### Workbook Range

| Action | Operation | Description |
| --- | --- | --- |
| [Get Worksheet Used Range](actions/get-worksheet-used-range.md) | read | Retrieves a worksheet's used range from Microsoft 365. |

### Worksheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Worksheet in Workbook](actions/create-worksheet-in-workbook.md) | create | Creates a worksheet in a Microsoft 365 workbook. |
| [List Worksheets](actions/list-worksheets.md) | read | Retrieves worksheets from a Microsoft 365 workbook. |

