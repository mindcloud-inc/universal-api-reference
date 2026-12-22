# <img src="https://images.mindcloud.co/apps/icons/e49fc3997536ff05dd624448cb9d2aacfafb09c1_1776102707014.png" alt="Umbler Talk logo" width="28" height="28"> Umbler Talk: Universal API

Manage WhatsApp chats, contacts, messages, and support workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/umblerTalk/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.umbler.com/home
- **Vendor API docs:** https://app-utalk.umbler.com/api/docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Member](actions/get-current-member.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-current-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Umbler Talk. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from Umbler Talk. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/create-chat.md) | create | Finds a chat in Umbler Talk, or creates one if needed. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from Umbler Talk. |
| [List Chats](actions/list-chats.md) | read | Retrieves chats from Umbler Talk. |
| [List Contact Chats](actions/list-contact-chats.md) | read | Retrieves a contact's chats from Umbler Talk. |
| [Mark Chat Read](actions/mark-chat-read.md) | update | Marks a chat as read in Umbler Talk. |
| [Mark Chat Unread](actions/mark-chat-unread.md) | update | Marks a chat as unread in Umbler Talk. |
| [Update Chat](actions/update-chat.md) | update | Updates an existing chat in Umbler Talk. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Umbler Talk. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Umbler Talk. |
| [Get Contact By Phone](actions/get-contact-by-phone.md) | read | Finds a contact in Umbler Talk by phone number. |
| [Get Contact Profile](actions/get-contact-profile.md) | read | Retrieves a contact profile from Umbler Talk. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Umbler Talk. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Umbler Talk. |

### Contact Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create | Creates a contact note in Umbler Talk. |
| [Delete Contact Note](actions/delete-contact-note.md) | delete | Deletes a contact note from Umbler Talk. |
| [Get Contact Note](actions/get-contact-note.md) | read | Retrieves a contact note from Umbler Talk. |
| [List Contact Notes](actions/list-contact-notes.md) | read | Retrieves a contact's notes from Umbler Talk. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Member](actions/get-current-member.md) | read | Retrieves the current member profile from Umbler Talk. |
| [List Online Members](actions/list-online-members.md) | read | Retrieves online members from Umbler Talk. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Message](actions/edit-message.md) | update | Updates an existing message in Umbler Talk. |
| [Forward Message](actions/forward-message.md) | create | Forwards a message in Umbler Talk. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Umbler Talk. |
| [List Chat Favorite Messages](actions/list-chat-favorite-messages.md) | read | Retrieves a chat's favorite messages from Umbler Talk. |
| [List Chat Relative Messages](actions/list-chat-relative-messages.md) | read | Retrieves chat messages around a selected date in Umbler Talk. |
| [Send Message](actions/send-message.md) | create | Creates a message in Umbler Talk. |
| [Send Simplified Message](actions/send-simplified-message.md) | create | Creates a simplified message in Umbler Talk. |

### Message Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message Reaction](actions/create-message-reaction.md) | create | Creates a message reaction in Umbler Talk. |

### Message State

| Action | Operation | Description |
| --- | --- | --- |
| [List Message States](actions/list-message-states.md) | read | Retrieves a message's state history from Umbler Talk. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization summary from Umbler Talk. |
| [Get Organization Credits](actions/get-organization-credits.md) | read | Retrieves organization conversation limits from Umbler Talk. |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves organization details from Umbler Talk. |

### Quick Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quick Answer](actions/create-quick-answer.md) | create | Creates a new quick answer in Umbler Talk. |
| [List Quick Answers](actions/list-quick-answers.md) | read | Retrieves quick answers from Umbler Talk. |

### Sector

| Action | Operation | Description |
| --- | --- | --- |
| [List Sectors](actions/list-sectors.md) | read | Retrieves sectors from Umbler Talk. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Umbler Talk. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Umbler Talk. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Umbler Talk. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Umbler Talk. |

