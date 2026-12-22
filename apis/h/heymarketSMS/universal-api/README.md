# <img src="https://images.mindcloud.co/apps/icons/heymarket-sms_1773694396887.png" alt="Heymarket SMS logo" width="28" height="28"> Heymarket SMS: Universal API

Manage contacts, conversations, and messages in Heymarket

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/heymarketSMS/latest
- **Category:** Communication / Team Messaging
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.heymarket.com/
- **Vendor API docs:** https://heymarket.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (27)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Create Contacts](actions/batch-create-contacts.md) | create |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Get Contact Status](actions/get-contact-status.md) | read |  |
| [List Contact Fields](actions/list-contact-fields.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Set Contact Status](actions/set-contact-status.md) | update |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Close Conversation](actions/close-conversation.md) | update |  |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |
| [Mark Conversation Read](actions/mark-conversation-read.md) | update |  |
| [Mark Conversation Unread](actions/mark-conversation-unread.md) | update |  |
| [Open Conversation](actions/open-conversation.md) | update |  |
| [Reassign Conversation](actions/reassign-conversation.md) | update |  |

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [List Inboxes](actions/list-inboxes.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation Message History](actions/get-conversation-message-history.md) | read |  |
| [List Team Messages](actions/list-team-messages.md) | read |  |
| [Send Message](actions/send-message.md) | create |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create |  |
| [Get Schedule](actions/get-schedule.md) | read |  |
| [Update Schedule](actions/update-schedule.md) | update |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |
| [Update Template](actions/update-template.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read |  |

