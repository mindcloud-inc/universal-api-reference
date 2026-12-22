# <img src="https://images.mindcloud.co/apps/icons/big-mailer_1774377207752.png" alt="BigMailer logo" width="28" height="28"> BigMailer: Universal API

Manage brands, contacts, lists, templates, and email campaigns.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bigMailer/latest
- **Category:** Communication / Email Communications
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bigmailer.io/
- **Vendor API docs:** https://docs.bigmailer.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Brands](actions/list-brands.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigMailer/actions/list-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brand](actions/get-brand.md) | read | Retrieves a brand from your BigMailer account. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from your BigMailer account. |
| [Update Brand](actions/update-brand.md) | update | Updates an existing brand in BigMailer. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from your BigMailer account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in a BigMailer brand. |
| [Create or Update Contact](actions/create-or-update-contact.md) | update | Creates a new contact in a BigMailer brand, or updates an existing one that matches the email address. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from a BigMailer brand. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from a BigMailer brand. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a BigMailer brand. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in a BigMailer brand. |

### Contactbatch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Batch Status](actions/get-contact-batch-status.md) | read | Retrieves the status of a contact batch from a BigMailer brand. |
| [Upload Contact Batch](actions/upload-contact-batch.md) | create | Uploads a batch of contacts to create or update asynchronously in a BigMailer brand. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in a BigMailer brand. |
| [Delete Field](actions/delete-field.md) | delete | Deletes a field from a BigMailer brand. |
| [Get Field](actions/get-field.md) | read | Retrieves a field from a BigMailer brand. |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from a BigMailer brand. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in a BigMailer brand. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in a BigMailer brand. |
| [Delete List](actions/delete-list.md) | delete | Deletes a list from BigMailer while keeping contacts intact. |
| [Get List](actions/get-list.md) | read | Retrieves a list from a BigMailer brand. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from a BigMailer brand. |
| [Update List](actions/update-list.md) | update | Updates an existing list in a BigMailer brand. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in a BigMailer brand. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from a BigMailer brand. |

