# <img src="https://images.mindcloud.co/apps/icons/weblucy-icon-square_1776105937272.png" alt="WEBLUCY logo" width="28" height="28"> WEBLUCY: Universal API

WEBLUCY is a website builder and CRM platform with REST APIs for contacts, members, products, orders, forms, bookings, subscriber lists, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wEBLUCY/latest
- **Category:** Website & App Building / CMS
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://weblucy.com
- **Vendor API docs:** https://websitebuilder.docs.apiary.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wEBLUCY/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (37)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from WEBLUCY. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Categories](actions/list-product-categories.md) | read | Retrieves product categories from WEBLUCY. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in WEBLUCY. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from WEBLUCY. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from WEBLUCY. |
| [Search Contact by Email](actions/search-contact-by-email.md) | read | Finds contacts in WEBLUCY by email address. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in WEBLUCY. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from WEBLUCY. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves form submissions from WEBLUCY. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member Group](actions/create-member-group.md) | create | Creates a new member group in WEBLUCY. |
| [Delete Member Group](actions/delete-member-group.md) | delete | Deletes an existing member group from WEBLUCY. |
| [Get Member Group](actions/get-member-group.md) | read | Retrieves a member group from WEBLUCY. |
| [List Member Groups](actions/list-member-groups.md) | read | Retrieves member groups from WEBLUCY. |
| [Update Member Group](actions/update-member-group.md) | update | Updates an existing member group in WEBLUCY. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber List](actions/create-subscriber-list.md) | create | Creates a new subscriber list in WEBLUCY. |
| [Delete Subscriber List](actions/delete-subscriber-list.md) | delete | Deletes an existing subscriber list from WEBLUCY. |
| [Get Subscriber List](actions/get-subscriber-list.md) | read | Retrieves a subscriber list from WEBLUCY. |
| [List Subscriber Lists](actions/list-subscriber-lists.md) | read | Retrieves subscriber lists from WEBLUCY. |
| [Update Subscriber List](actions/update-subscriber-list.md) | update | Updates an existing subscriber list in WEBLUCY. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create | Creates a new member in WEBLUCY. |
| [Delete Member](actions/delete-member.md) | delete | Deletes an existing member from WEBLUCY. |
| [Get Member](actions/get-member.md) | read | Retrieves a member from WEBLUCY. |
| [List Members](actions/list-members.md) | read | Retrieves members from WEBLUCY. |
| [Search Member by Email](actions/search-member-by-email.md) | read | Finds members in WEBLUCY by email address. |
| [Update Member](actions/update-member.md) | update | Updates an existing member in WEBLUCY. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from WEBLUCY. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from WEBLUCY. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in WEBLUCY. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in WEBLUCY. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from WEBLUCY. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from WEBLUCY. |
| [List Products](actions/list-products.md) | read | Retrieves products from WEBLUCY. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in WEBLUCY. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Start Member Session](actions/start-member-session.md) | create | Starts a member session in WEBLUCY. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in WEBLUCY. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from WEBLUCY. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from WEBLUCY. |

