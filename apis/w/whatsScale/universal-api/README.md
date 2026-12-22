# <img src="https://images.mindcloud.co/apps/icons/whatsscale-icon_1776698839496.png" alt="WhatsScale logo" width="28" height="28"> WhatsScale: Universal API

WhatsScale automates WhatsApp messaging, sessions, contacts, stories, phone validation, and CRM contact management through the WhatsScale REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whatsScale/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://whatsscale.com
- **Vendor API docs:** https://whatsscale.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Authentication](actions/test-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whatsScale/actions/test-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Test Authentication](actions/test-authentication.md) | read | Retrieves your authentication details from WhatsScale. |

### Crm Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Contact](actions/create-crm-contact.md) | create | Creates a CRM contact in WhatsScale. |
| [Delete CRM Contact](actions/delete-crm-contact.md) | delete | Deletes an existing CRM contact from WhatsScale. |
| [Find CRM Contact by Phone](actions/find-crm-contact-by-phone.md) | read | Finds a CRM contact in WhatsScale by phone number. |
| [Get CRM Contact](actions/get-crm-contact.md) | read | Retrieves a CRM contact from WhatsScale. |
| [List CRM Contacts](actions/list-crm-contacts.md) | read | Retrieves CRM contacts from your WhatsScale account. |
| [Update CRM Contact](actions/update-crm-contact.md) | update | Updates an existing CRM contact in WhatsScale. |

### Crm Contact Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag to CRM Contact](actions/add-tag-to-crm-contact.md) | update | Adds a tag to an existing WhatsScale CRM contact. |
| [Remove Tag from CRM Contact](actions/remove-tag-from-crm-contact.md) | update | Removes a tag from an existing WhatsScale CRM contact. |

### Crm Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List CRM Tags](actions/list-crm-tags.md) | read | Retrieves CRM tags from your WhatsScale account. |

### Document Send Job

| Action | Operation | Description |
| --- | --- | --- |
| [Send Document](actions/send-document.md) | create | Creates a document send job in WhatsScale. |

### Image Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Image](actions/send-image.md) | create | Sends an image message through WhatsScale. |

### Image Story Job

| Action | Operation | Description |
| --- | --- | --- |
| [Post Image Story](actions/post-image-story.md) | create | Creates an image story job in WhatsScale. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Check Job Status](actions/check-job-status.md) | read | Retrieves an async job status from WhatsScale. |

### Location Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Location](actions/send-location.md) | create | Sends a location message through WhatsScale. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Text Message](actions/send-text-message.md) | create | Sends a text message through WhatsScale. |

### Poll Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Poll](actions/send-poll.md) | create | Sends a poll message through WhatsScale. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [List Sessions](actions/list-sessions.md) | read | Retrieves WhatsApp sessions linked to your WhatsScale account. |

### Text Story Job

| Action | Operation | Description |
| --- | --- | --- |
| [Post Text Story](actions/post-text-story.md) | create | Creates a text story job in WhatsScale. |

### Video Send Job

| Action | Operation | Description |
| --- | --- | --- |
| [Send Video](actions/send-video.md) | create | Creates a video send job in WhatsScale. |

### Video Story Job

| Action | Operation | Description |
| --- | --- | --- |
| [Post Video Story](actions/post-video-story.md) | create | Creates a video story job in WhatsScale. |

### Whatsapp Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List WhatsApp Contacts](actions/list-whats-app-contacts.md) | read | Retrieves WhatsApp contacts from a WhatsScale session. |

### Whatsapp Group

| Action | Operation | Description |
| --- | --- | --- |
| [List WhatsApp Groups](actions/list-whats-app-groups.md) | read | Retrieves WhatsApp groups from a WhatsScale session. |

### Whatsapp Number Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check WhatsApp Number](actions/check-whats-app-number.md) | read | Checks whether a phone number uses WhatsApp via WhatsScale. |

