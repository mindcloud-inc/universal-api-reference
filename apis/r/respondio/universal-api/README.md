# <img src="https://images.mindcloud.co/apps/icons/respondio_1773263222190.png" alt="respond.io logo" width="28" height="28"> respond.io: Universal API

Manage respond.io conversations, contacts, channels, messages, and workspace users

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/respondio/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://respond.io/
- **Vendor API docs:** https://developers.respond.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/respondio/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

## Actions (24)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from respond.io. |
| [List Contact Channels](actions/list-contact-channels.md) | read | Retrieves contact channels from respond.io. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in respond.io. |
| [Create Or Update Contact](actions/create-or-update-contact.md) | update | Finds a contact in respond.io, or creates one if no match is found. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from respond.io. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from respond.io. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from respond.io. |
| [Merge Contacts](actions/merge-contacts.md) | update | Merges two contacts in respond.io. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in respond.io. |
| [Update Contact Lifecycle](actions/update-contact-lifecycle.md) | update | Updates a contact lifecycle in respond.io. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Or Unassign Conversation](actions/assign-or-unassign-conversation.md) | update | Updates a conversation assignee in respond.io. |
| [Open Or Close Conversation](actions/open-or-close-conversation.md) | update | Updates a conversation status in respond.io. |

### Customfield

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in respond.io. |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves a custom field from respond.io. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from respond.io. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Closing Notes](actions/list-closing-notes.md) | read | Retrieves closing notes from respond.io. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags](actions/add-tags.md) | create | Adds tags to a contact in respond.io. |
| [Create Space Tag](actions/create-space-tag.md) | create | Creates a new space tag in respond.io. |
| [Delete Space Tag](actions/delete-space-tag.md) | delete | Deletes a space tag from respond.io. |
| [Delete Tags](actions/delete-tags.md) | delete | Deletes tags from a contact in respond.io. |
| [Update Space Tag](actions/update-space-tag.md) | update | Updates an existing space tag in respond.io. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Templates](actions/list-message-templates.md) | read | Retrieves message templates from respond.io. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from respond.io. |
| [List Users](actions/list-users.md) | read | Retrieves users from respond.io. |

