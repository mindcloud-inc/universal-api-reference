# <img src="https://images.mindcloud.co/apps/icons/cliengo_1773760207591.png" alt="Cliengo logo" width="28" height="28"> Cliengo: Universal API

Manage sites, contacts, chatbots, and customer conversations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cliengo/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cliengo.com
- **Vendor API docs:** https://developers.cliengo.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact History](actions/get-contact-history.md) | read |  |

### Chatbot

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Chatbot](actions/get-site-chatbot.md) | read |  |
| [List Chatbots](actions/list-chatbots.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Tags](actions/add-contact-tags.md) | update |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |
| [Update Contact Status](actions/update-contact-status.md) | update |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Count Site Conversations](actions/count-site-conversations.md) | read |  |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Message](actions/create-contact-message.md) | create |  |
| [List Contact Messages](actions/list-contact-messages.md) | read |  |
| [List Conversation Messages](actions/list-conversation-messages.md) | read |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create |  |
| [List Contact Notes](actions/list-contact-notes.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read |  |
| [List Sites](actions/list-sites.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

