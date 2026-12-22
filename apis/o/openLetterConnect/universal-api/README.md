# <img src="https://images.mindcloud.co/apps/icons/images-11_1775827318930.png" alt="Open Letter Connect logo" width="28" height="28"> Open Letter Connect: Universal API

Manage direct mail operations in Open Letter Connect, including products, templates, contacts, custom fields, order proofs, and order history.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openLetterConnect/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openletterconnect.com/
- **Vendor API docs:** https://api-docs.openletterconnect.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Product Types](actions/get-product-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/get-product-types/run" \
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
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Open Letter Connect. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Open Letter Connect. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Open Letter Connect. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Open Letter Connect. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Open Letter Connect. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a custom field in Open Letter Connect. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes a custom field from Open Letter Connect. |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves a custom field from Open Letter Connect. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Open Letter Connect. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates a custom field in Open Letter Connect. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates an order in Open Letter Connect. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Open Letter Connect. |
| [Get Order Details](actions/get-order-details.md) | read | Retrieves order details from Open Letter Connect. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Open Letter Connect. |
| [View Order Proof](actions/view-order-proof.md) | read | Retrieves an order proof from Open Letter Connect. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Details](actions/get-product-details.md) | read | Retrieves product details from Open Letter Connect. |
| [Get Product Types](actions/get-product-types.md) | read | Retrieves product types from Open Letter Connect. |
| [List Products](actions/list-products.md) | read | Retrieves products from Open Letter Connect. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a template in Open Letter Connect. |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from Open Letter Connect. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Open Letter Connect. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Open Letter Connect. |
| [Update Template](actions/update-template.md) | update | Updates a template in Open Letter Connect. |
| [Upload Template](actions/upload-template.md) | create | Uploads a template to Open Letter Connect. |

