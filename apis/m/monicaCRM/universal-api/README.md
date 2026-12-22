# <img src="https://images.mindcloud.co/apps/icons/25832602_1775771296191.png" alt="Monica CRM logo" width="28" height="28"> Monica CRM: Universal API

Personal CRM for contacts, activities, notes, reminders, tasks, companies, and documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/monicaCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.monicahq.com/
- **Vendor API docs:** https://www.monicahq.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Me](actions/get-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Monica CRM. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Monica CRM. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from Monica CRM. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Monica CRM. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Monica CRM. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Monica CRM. |

### Journal Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Journal Entry](actions/get-journal-entry.md) | read | Retrieves a journal entry from Monica CRM. |
| [List Journal Entries](actions/list-journal-entries.md) | read | Retrieves journal entries from Monica CRM. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Monica CRM. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Reminders](actions/list-reminders.md) | read | Retrieves reminders from Monica CRM. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Monica CRM. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Monica CRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Monica CRM. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in Monica CRM. |
| [Delete Conversation](actions/delete-conversation.md) | delete | Deletes an existing conversation from Monica CRM. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Monica CRM. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from Monica CRM. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in Monica CRM. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity Type](actions/create-activity-type.md) | create | Creates a new activity type in Monica CRM. |
| [Create Contact Field Type](actions/create-contact-field-type.md) | create | Creates a new contact field type in Monica CRM. |
| [Delete Activity Type](actions/delete-activity-type.md) | delete | Deletes an existing activity type from Monica CRM. |
| [Delete Contact Field Type](actions/delete-contact-field-type.md) | delete | Deletes an existing contact field type from Monica CRM. |
| [Get Activity Type](actions/get-activity-type.md) | read | Retrieves an activity type from Monica CRM. |
| [Get Contact Field Type](actions/get-contact-field-type.md) | read | Retrieves a contact field type from Monica CRM. |
| [Get Gift](actions/get-gift.md) | read | Retrieves a gift from Monica CRM. |
| [List Activity Types](actions/list-activity-types.md) | read | Retrieves activity types from Monica CRM. |
| [List Contact Field Types](actions/list-contact-field-types.md) | read | Retrieves contact field types from Monica CRM. |
| [List Gifts](actions/list-gifts.md) | read | Retrieves gifts from Monica CRM. |
| [Update Activity Type](actions/update-activity-type.md) | update | Updates an existing activity type in Monica CRM. |
| [Update Contact Field Type](actions/update-contact-field-type.md) | update | Updates an existing contact field type in Monica CRM. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Me](actions/get-me.md) | read | Retrieves your user profile from Monica CRM. |

