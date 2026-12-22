# <img src="https://images.mindcloud.co/apps/icons/lightfunnels-icon-512_1776451232416.png" alt="Lightfunnels logo" width="28" height="28"> Lightfunnels: Universal API

OAuth2 GraphQL API for Lightfunnels funnels, products, orders, customers, discounts, reviews, segments, stores, settings, bundles, collections, shipping rate groups, and app charges.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lightfunnels/latest
- **Category:** Commerce
- **Actions:** 63
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lightfunnels.com
- **Vendor API docs:** https://developer.lightfunnels.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account Pixels](actions/retrieve-account-pixels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/retrieve-account-pixels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (63)

### Account.integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Facebook Conversion API Integration](actions/create-facebook-conversion-api-integration.md) | create |  |
| [Remove Integration](actions/remove-integration.md) | delete |  |
| [Retrieve Integrations](actions/retrieve-integrations.md) | read |  |

### Account.settings

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Account Pixels](actions/retrieve-account-pixels.md) | read |  |
| [Update Account Pixels](actions/update-account-pixels.md) | update |  |

### Account.webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |

### Commerce.appcharge

| Action | Operation | Description |
| --- | --- | --- |
| [Create App Charge](actions/create-app-charge.md) | create |  |
| [Get App Charge](actions/get-app-charge.md) | read |  |
| [List App Charges](actions/list-app-charges.md) | read |  |

### Commerce.bundle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bundle](actions/create-bundle.md) | create |  |
| [Delete Bundle](actions/delete-bundle.md) | delete |  |
| [Get Bundle](actions/get-bundle.md) | read |  |
| [List Bundles](actions/list-bundles.md) | read |  |
| [Update Bundle](actions/update-bundle.md) | update |  |

### Commerce.discount

| Action | Operation | Description |
| --- | --- | --- |
| [Create Discount](actions/create-discount.md) | create |  |
| [Delete Discount](actions/delete-discount.md) | delete |  |
| [Get Discount](actions/get-discount.md) | read |  |
| [List Discounts](actions/list-discounts.md) | read |  |
| [Update Discount](actions/update-discount.md) | update |  |

### Commerce.funnel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Funnel](actions/create-funnel.md) | create |  |
| [Delete Funnel](actions/delete-funnel.md) | delete |  |
| [Get Funnel](actions/get-funnel.md) | read |  |
| [List Funnels](actions/list-funnels.md) | read |  |
| [Update Funnel](actions/update-funnel.md) | update |  |

### Commerce.order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | delete |  |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [Update Order](actions/update-order.md) | update |  |

### Commerce.product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Products](actions/delete-products.md) | delete |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Commerce.review

| Action | Operation | Description |
| --- | --- | --- |
| [Create Review](actions/create-review.md) | create |  |
| [Delete Review](actions/delete-review.md) | delete |  |
| [Get Review](actions/get-review.md) | read |  |
| [List Reviews](actions/list-reviews.md) | read |  |
| [Update Review](actions/update-review.md) | update |  |

### Commerce.shippingrategroup

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipping Rate Group](actions/create-shipping-rate-group.md) | create |  |
| [Delete Shipping Rate Group](actions/delete-shipping-rate-group.md) | delete |  |
| [List Shipping Rate Groups](actions/list-shipping-rate-groups.md) | read |  |
| [Update Shipping Rate Group](actions/update-shipping-rate-group.md) | update |  |

### Commerce.store

| Action | Operation | Description |
| --- | --- | --- |
| [Add Products to Store](actions/add-products-to-store.md) | update |  |
| [Create Store](actions/create-store.md) | create |  |
| [Delete Store](actions/delete-store.md) | delete |  |
| [Get Store](actions/get-store.md) | read |  |
| [List Stores](actions/list-stores.md) | read |  |
| [Update Store](actions/update-store.md) | update |  |

### Content.collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create |  |
| [Delete Collection](actions/delete-collection.md) | delete |  |
| [Get Collection](actions/get-collection.md) | read |  |
| [List Collections](actions/list-collections.md) | read |  |
| [Update Collection](actions/update-collection.md) | update |  |

### Crm.customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Crm.segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create |  |
| [Delete Segment](actions/delete-segment.md) | delete |  |
| [Get Segment](actions/get-segment.md) | read |  |
| [List Segments](actions/list-segments.md) | read |  |
| [Update Segment](actions/update-segment.md) | update |  |

