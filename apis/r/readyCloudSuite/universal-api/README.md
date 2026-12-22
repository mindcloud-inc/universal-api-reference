# <img src="https://images.mindcloud.co/apps/icons/ready-cloud-suite_1774871632627.png" alt="ReadyCloud Suite logo" width="28" height="28"> ReadyCloud Suite: Universal API

ReadyCloud Suite is a multichannel order and shipping operations platform with APIs for organizations, orders, boxes, tracking, items, notes, packaging, products, contacts, insurance, wallet subaccounts, events, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/readyCloudSuite/latest
- **Category:** Commerce
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.readycloud.com/
- **Vendor API docs:** https://www.readycloud.com/static/api-doc/v2/02-apireference-v2-00-intro.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/readyCloudSuite/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in ReadyCloud Suite. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from ReadyCloud Suite. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from ReadyCloud Suite. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in ReadyCloud Suite. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracking Detail](actions/get-tracking-detail.md) | read | Retrieves a tracking entry from ReadyCloud Suite. |
| [List Tracking](actions/list-tracking.md) | read | Retrieves tracking entries from ReadyCloud Suite. |

### Inventory Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Packaging](actions/create-packaging.md) | create | Creates a new packaging record in ReadyCloud Suite. |
| [Get Packaging](actions/get-packaging.md) | read | Retrieves a packaging record from ReadyCloud Suite. |
| [List Packaging](actions/list-packaging.md) | read | Retrieves packaging from ReadyCloud Suite. |
| [Update Packaging](actions/update-packaging.md) | update | Updates an existing packaging record in ReadyCloud Suite. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in ReadyCloud Suite. |
| [Get Note](actions/get-note.md) | read | Retrieves a note from ReadyCloud Suite. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from ReadyCloud Suite. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in ReadyCloud Suite. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from ReadyCloud Suite. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in ReadyCloud Suite. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from ReadyCloud Suite. |
| [List Products](actions/list-products.md) | read | Retrieves products from ReadyCloud Suite. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in ReadyCloud Suite. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in ReadyCloud Suite. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from ReadyCloud Suite. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from ReadyCloud Suite. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in ReadyCloud Suite. |

### Shipment Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in ReadyCloud Suite. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from ReadyCloud Suite. |
| [List Items](actions/list-items.md) | read | Retrieves items from ReadyCloud Suite. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in ReadyCloud Suite. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Box](actions/create-box.md) | create | Creates a new box in ReadyCloud Suite. |
| [Get Box](actions/get-box.md) | read | Retrieves a box from ReadyCloud Suite. |
| [List Boxes](actions/list-boxes.md) | read | Retrieves boxes from ReadyCloud Suite. |
| [Update Box](actions/update-box.md) | update | Updates an existing box in ReadyCloud Suite. |

