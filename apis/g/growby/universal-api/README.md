# <img src="https://images.mindcloud.co/apps/icons/mask-group-1_1781897432956.png" alt="Growby logo" width="28" height="28"> Growby: Universal API

Growby provides WhatsApp Business API access and marketing automation for managing contacts, groups, and message delivery.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/growby/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.growby.net
- **Vendor API docs:** https://www.postman.com/growby-documentation/growby-api/documentation/i4ul9w0/growby-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growby/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Growby. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Growby. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Growby. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Growby. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Group By Group ID](actions/add-contact-to-group-by-group-id.md) | create | Adds a contact to a Growby group by group ID. |
| [Add Contact To Group By Group Name](actions/add-contact-to-group-by-group-name.md) | create | Adds a contact to a Growby group by group name. |
| [Bulk Add Contacts To Group By Group ID](actions/bulk-add-contacts-to-group-by-group-id.md) | create | Adds multiple contacts to a Growby group by group ID. |
| [Bulk Add Contacts To Group By Group Name](actions/bulk-add-contacts-to-group-by-group-name.md) | create | Adds multiple contacts to a Growby group by group name. |
| [Create Group](actions/create-group.md) | create | Creates a new group in Growby. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Growby. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Carousel Template Message](actions/send-carousel-template-message.md) | create | Sends a carousel template message through Growby. |
| [Send Document Message](actions/send-document-message.md) | create | Sends a document message through Growby. |
| [Send Image Reply Message](actions/send-image-reply-message.md) | create | Sends an image reply message through Growby. |
| [Send Interactive Template Message](actions/send-interactive-template-message.md) | create | Sends an interactive template message through Growby. |
| [Send Media Message](actions/send-media-message.md) | create | Sends a media message through Growby. |
| [Send Media Template Message](actions/send-media-template-message.md) | create | Sends a media template message through Growby. |
| [Send Media Template Message With Parameters](actions/send-media-template-message-with-parameters.md) | create | Sends a parameterized media template message through Growby. |
| [Send Message V2](actions/send-message-v2.md) | create | Sends a message through Growby v2. |
| [Send Template Message](actions/send-template-message.md) | create | Sends a template message through Growby. |
| [Send Template Message With Parameters](actions/send-template-message-with-parameters.md) | create | Sends a parameterized template message through Growby. |
| [Send Text Message](actions/send-text-message.md) | create | Sends a text message through Growby. |
| [Send Text Reply Message](actions/send-text-reply-message.md) | create | Sends a text reply message through Growby. |
| [Send Text Template Message](actions/send-text-template-message.md) | create | Sends a text template message through Growby. |
| [Send Video Message](actions/send-video-message.md) | create | Sends a video message through Growby. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Templates](actions/list-message-templates.md) | read | Retrieves message templates from Growby. |

