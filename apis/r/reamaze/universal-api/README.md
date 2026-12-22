# <img src="https://images.mindcloud.co/apps/icons/reamaze-icon_1773948900798.png" alt="Reamaze logo" width="28" height="28"> Reamaze: Universal API

Reamaze is a customer support platform for conversations, contacts, channels, knowledge base content, staff workflows, response templates, reports, and status-page incidents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reamaze/latest
- **Category:** Support / Ticketing
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.reamaze.com
- **Vendor API docs:** https://www.reamaze.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Conversations](actions/list-conversations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create |  |
| [Get Article](actions/get-article.md) | read |  |
| [List Articles](actions/list-articles.md) | read |  |
| [Update Article](actions/update-article.md) | update |  |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read |  |
| [List Channels](actions/list-channels.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Contact Identity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Identity](actions/create-identity.md) | create |  |
| [List Contact Identities](actions/list-contact-identities.md) | read |  |

### Contact Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create |  |
| [Delete Contact Note](actions/delete-contact-note.md) | delete |  |
| [List Contact Notes](actions/list-contact-notes.md) | read |  |
| [Update Contact Note](actions/update-contact-note.md) | update |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Create Message](actions/create-message.md) | create |  |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |
| [Update Conversation](actions/update-conversation.md) | update |  |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident](actions/create-incident.md) | create |  |
| [Get Incident](actions/get-incident.md) | read |  |
| [List Incidents](actions/list-incidents.md) | read |  |
| [Update Incident](actions/update-incident.md) | update |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Summary Report](actions/get-channel-summary-report.md) | read |  |
| [Get Response Time Report](actions/get-response-time-report.md) | read |  |
| [Get Staff Report](actions/get-staff-report.md) | read |  |
| [Get Tags Report](actions/get-tags-report.md) | read |  |
| [Get Volume Report](actions/get-volume-report.md) | read |  |

### Response Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Response Template](actions/create-response-template.md) | create |  |
| [Get Response Template](actions/get-response-template.md) | read |  |
| [List Response Templates](actions/list-response-templates.md) | read |  |
| [Update Response Template](actions/update-response-template.md) | update |  |

### Satisfaction Rating

| Action | Operation | Description |
| --- | --- | --- |
| [List Satisfaction Ratings](actions/list-satisfaction-ratings.md) | read |  |

### Staff User

| Action | Operation | Description |
| --- | --- | --- |
| [Create Staff](actions/create-staff.md) | create |  |
| [List Staff](actions/list-staff.md) | read |  |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [List Systems](actions/list-systems.md) | read |  |

