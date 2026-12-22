# <img src="https://images.mindcloud.co/apps/icons/quentn_1773757571581.png" alt="Quentn logo" width="28" height="28"> Quentn: Universal API

Quentn integration for contacts, terms, custom fields, email, and campaign triggers using Quentn's public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quentn/latest
- **Category:** Marketing
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quentn.com/
- **Vendor API docs:** https://help.quentn.com/hc/en-150/sections/4517317189009-API-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contact Comments](actions/list-contact-comments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "123"
  }
}'
```

## Actions (21)

### Campaign Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact to Campaign](actions/add-contact-to-campaign.md) | create |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Retrieve Contact](actions/retrieve-contact.md) | read |  |
| [Retrieve Contacts by Mail](actions/retrieve-contacts-by-mail.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Contact Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Comment](actions/add-contact-comment.md) | create |  |
| [List Contact Comments](actions/list-contact-comments.md) | read |  |
| [Update Contact Comment](actions/update-contact-comment.md) | update |  |

### Contact Term

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Terms](actions/list-contact-terms.md) | read |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create |  |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |
| [Retrieve Custom Field by ID](actions/retrieve-custom-field-by-id.md) | read |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-email.md) | create |  |
| [Retrieve Email](actions/retrieve-email.md) | read |  |

### Email Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create |  |

### Mail Sender

| Action | Operation | Description |
| --- | --- | --- |
| [List Mail Senders](actions/list-mail-senders.md) | read |  |

### Term

| Action | Operation | Description |
| --- | --- | --- |
| [Create Term](actions/create-term.md) | create |  |
| [List Terms](actions/list-terms.md) | read |  |
| [Retrieve Term by ID](actions/retrieve-term-by-id.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

