# <img src="https://images.mindcloud.co/apps/icons/mailtrap_1774552261141.png" alt="Mailtrap logo" width="28" height="28"> Mailtrap: Universal API

Mailtrap operational API wrapper for sending domains, stats, contacts, contact lists, and templates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailtrap/latest
- **Category:** Communication / Email Communications
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailtrap.io
- **Vendor API docs:** https://docs.mailtrap.io/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Permissions](actions/list-permissions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailtrap/actions/list-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Mailtrap. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Mailtrap. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Mailtrap. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Mailtrap. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Template](actions/create-email-template.md) | create | Creates a new email template in Mailtrap. |
| [Delete Email Template](actions/delete-email-template.md) | delete | Deletes an existing email template from Mailtrap. |
| [Get Email Template](actions/get-email-template.md) | read | Retrieves an email template from Mailtrap. |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves email templates from Mailtrap. |
| [Update Email Template](actions/update-email-template.md) | update | Updates an existing email template in Mailtrap. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sending Domain](actions/create-sending-domain.md) | create | Creates a new sending domain in Mailtrap. |
| [Delete Sending Domain](actions/delete-sending-domain.md) | delete | Deletes an existing sending domain from Mailtrap. |
| [Get Sending Domain](actions/get-sending-domain.md) | read | Retrieves a sending domain from Mailtrap. |
| [List Sending Domains](actions/list-sending-domains.md) | read | Retrieves sending domains from Mailtrap. |
| [Send Setup Instructions](actions/send-setup-instructions.md) | create | Sends sending domain setup instructions from Mailtrap. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in Mailtrap. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from Mailtrap. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from Mailtrap. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from Mailtrap. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in Mailtrap. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Permissions](actions/list-permissions.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sending Stats](actions/get-sending-stats.md) | read | Retrieves sending stats from Mailtrap. |
| [Get Sending Stats by Categories](actions/get-sending-stats-by-categories.md) | read | Retrieves Mailtrap sending stats by category. |
| [Get Sending Stats by Date](actions/get-sending-stats-by-date.md) | read | Retrieves Mailtrap sending stats by date. |
| [Get Sending Stats by Domains](actions/get-sending-stats-by-domains.md) | read | Retrieves Mailtrap sending stats by domain. |

