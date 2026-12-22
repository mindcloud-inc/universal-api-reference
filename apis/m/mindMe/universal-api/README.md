# <img src="https://images.mindcloud.co/apps/icons/icon-144x144_1776976798896.png" alt="MindMe logo" width="28" height="28"> MindMe: Universal API

MindMe mobile marketing and account platform integration scaffold.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mindMe/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mindmemobile.com/
- **Vendor API docs:** https://www.mindmemobile.com/platform/app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Access Token](actions/get-access-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/get-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | read | Retrieves an access token from MindMe. |

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List CRM Calendar Activities](actions/list-crm-calendar-activities.md) | read | Retrieves CRM calendar activities from MindMe. |

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Appointment](actions/create-crm-appointment.md) | create | Creates a new CRM appointment in MindMe. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in MindMe. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from MindMe. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from MindMe. |
| [Update Campaign Routes](actions/update-campaign-routes.md) | update | Updates campaign routes in MindMe. |
| [Update Campaign Schedule](actions/update-campaign-schedule.md) | update | Updates a campaign schedule in MindMe. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List Inboxes](actions/list-inboxes.md) | read | Retrieves inboxes from MindMe. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in MindMe. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from MindMe. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from MindMe. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from MindMe. |
| [List Contacts By List](actions/list-contacts-by-list.md) | read | Retrieves contacts from a list in MindMe. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in MindMe. |
| [Update Contact Categories](actions/update-contact-categories.md) | update | Adds or removes contact categories in MindMe. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Transfer Conversation](actions/create-or-transfer-conversation.md) | create | Creates or transfers a conversation in MindMe. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from MindMe. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in MindMe. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from MindMe. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in MindMe. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from MindMe. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Media Files](actions/list-media-files.md) | read | Retrieves media files from MindMe. |
| [Upload Media File](actions/upload-media-file.md) | create | Uploads a media file to MindMe. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in MindMe. |
| [Create Smart List](actions/create-smart-list.md) | create | Creates a new smart list in MindMe. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from MindMe. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Messages](actions/list-conversation-messages.md) | read | Retrieves conversation messages from MindMe. |
| [Send Conversation Message](actions/send-conversation-message.md) | create | Creates a new conversation message in MindMe. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create | Creates a new contact note in MindMe. |
| [List Contact Notes](actions/list-contact-notes.md) | read | Retrieves contact notes from MindMe. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in MindMe. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from MindMe. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Task](actions/create-crm-task.md) | create | Creates a new CRM task in MindMe. |
| [List CRM Tasks](actions/list-crm-tasks.md) | read | Retrieves CRM tasks from MindMe. |

### Timezone Settings

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves time zones from MindMe. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts To Sequence](actions/add-contacts-to-sequence.md) | update | Adds contacts to a sequence in MindMe. |
| [Create Automation](actions/create-automation.md) | create | Creates a new automation in MindMe. |
| [List Automations](actions/list-automations.md) | read | Retrieves automations from MindMe. |
| [Update Automation Status](actions/update-automation-status.md) | update | Updates an automation status in MindMe. |

