# <img src="https://images.mindcloud.co/apps/icons/image-2820-vectorized_1776860358018.png" alt="Rithum for Brands logo" width="28" height="28"> Rithum for Brands: Universal API

Rithum for Brands was formerly know as ChannelAdvisor. Connect with more consumers by streamlining operations, expanding to new channels and growing sales from a centralized platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rithumForBrands/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rithum.com/
- **Vendor API docs:** https://knowledge.channeladvisor.com/kc?id=kb_category_main&kb_knowledge_base=fdc1945887cf4910b535a7183cbb35bd

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Profiles](actions/list-profiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Fulfillments](actions/get-order-fulfillments.md) | read | Retrieve all fulfillments for a specified order. |
| [List Fulfillments](actions/list-fulfillments.md) | read | Retrieve existing Fulfillments. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Product Quantity](actions/delete-product-quantity.md) | delete | Remove all Quantity for a Product at a specified Distribution Center. |
| [List Product Quantities](actions/list-product-quantities.md) | read | Retrieve Quantities for a specified Product at all Distribution Centers. |
| [Update Product Quantity](actions/update-product-quantity.md) | update | Update Product Quantity at one or more Distribution Centers. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Check Product Export Status](actions/check-product-export-status.md) | read |  |
| [Check Product Upload Status](actions/check-product-upload-status.md) | read |  |
| [Create a Product](actions/create-a-product.md) | create |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Order Items](actions/list-order-items.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Start Product Export](actions/start-product-export.md) | create |  |
| [Upload Product File](actions/upload-product-file.md) | create | Should send a XML template to bulk update items |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Profiles](actions/list-profiles.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item Fulfilment](actions/create-item-fulfilment.md) | create | Create Item fullfilment |
| [Create Order](actions/create-order.md) | create |  |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [Mark Order Exported](actions/post-order-exported.md) | read | Mark an Order as Exported. |
| [Mark Order Not Exported](actions/post-order-not-exported.md) | read | Mark an order as not exported. |
| [Ship Order](actions/ship-order.md) | update | Mark an entire order as shipped or partially shipped. |
| [Update Item Fullfilment](actions/update-item-fullfilment.md) | update | Update Item fullfilment |
| [Update Order](actions/update-order.md) | update | Update an Order |

### Selling Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read |  |

