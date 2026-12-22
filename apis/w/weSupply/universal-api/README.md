# <img src="https://images.mindcloud.co/apps/icons/we-supply_1775145112220.png" alt="WeSupply logo" width="28" height="28"> WeSupply: Universal API

WeSupply helps ecommerce teams power order tracking, shipping updates, returns, delivery estimates, SMS updates, and customer self-service experiences.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weSupply/latest
- **Category:** Commerce
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wesupplylabs.com
- **Vendor API docs:** https://documenter.getpostman.com/view/11859344/T17AiAYq

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Customer Data](actions/get-customer-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-customer-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Allowed Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Allowed Countries](actions/list-shipping-allowed-countries.md) | read | Retrieves shipping allowed countries from WeSupply. |

### Customer Data

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Customer Data](actions/delete-customer-data.md) | delete | Deletes customer data from WeSupply. |
| [Get Customer Data](actions/get-customer-data.md) | read | Retrieves customer data from WeSupply. |

### Delivery Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Delivery Date Quotes](actions/get-delivery-date-quotes.md) | read | Retrieves delivery date quotes from WeSupply. |

### Estimated Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Get Estimated Delivery By Order ID](actions/get-estimated-delivery-by-order-id.md) | read | Retrieves estimated delivery details from WeSupply by order ID. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Update Item Details](actions/update-item-details.md) | update | Updates item details in WeSupply. |

### Item Update

| Action | Operation | Description |
| --- | --- | --- |
| [List Updated Item Details](actions/list-updated-item-details.md) | read | Retrieves updated item details from WeSupply. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Order By External Order ID](actions/lookup-order-by-external-order-id.md) | read | Retrieves an order from WeSupply by external order ID. |
| [Lookup Order By Order ID](actions/lookup-order-by-order-id.md) | read | Retrieves an order from WeSupply by order ID. |
| [Lookup Orders By Customer Email](actions/lookup-orders-by-customer-email.md) | read | Finds orders in WeSupply by customer email. |

### Order Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Orders](actions/import-orders.md) | create | Creates orders in WeSupply from an order JSON payload. |

### Order Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Links](actions/get-order-links.md) | read | Retrieves WeSupply order links for external order IDs. |

### Recent Return

| Action | Operation | Description |
| --- | --- | --- |
| [List Recent Returns](actions/list-recent-returns.md) | read | Retrieves recent returns from WeSupply. |

### Return

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Return](actions/approve-return.md) | update | Approves an existing return in WeSupply. |
| [Cancel Return](actions/cancel-return.md) | update | Cancels an existing return in WeSupply. |
| [Get Return By Customer Email](actions/get-return-by-customer-email.md) | read | Retrieves a return from WeSupply by customer email. |
| [Get Return By External Order ID](actions/get-return-by-external-order-id.md) | read | Retrieves a return from WeSupply by external order ID. |
| [Get Return By Order ID](actions/get-return-by-order-id.md) | read | Retrieves a return from WeSupply by order ID. |
| [Get Return By Reference](actions/get-return-by-reference.md) | read | Retrieves a return from WeSupply by reference. |
| [List Returns By Page](actions/list-returns-by-page.md) | read | Retrieves a page of returns from WeSupply. |

### Return Quality Review

| Action | Operation | Description |
| --- | --- | --- |
| [Quality Review Return](actions/quality-review-return.md) | update | Updates return quality review in WeSupply. |

### Return Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Refund Return](actions/refund-return.md) | update | Issues a refund for a return in WeSupply. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Update Shipment](actions/update-shipment.md) | update | Updates a shipment in WeSupply. |

### Shipping Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipping Estimate For One Product](actions/get-shipping-estimate-for-one-product.md) | read | Retrieves a shipping estimate from WeSupply for one product. |
| [Get Shipping Estimates For Multiple Products](actions/get-shipping-estimates-for-multiple-products.md) | read | Retrieves shipping estimates from WeSupply for multiple products. |

### Sms Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe To SMS Notifications](actions/subscribe-to-sms-notifications.md) | create | Subscribes a customer to WeSupply SMS notifications. |
| [Unsubscribe From SMS Notifications](actions/unsubscribe-from-sms-notifications.md) | delete | Unsubscribes a customer from WeSupply SMS notifications. |

### Tracker

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tracker](actions/create-tracker.md) | create | Creates a shipment tracker in WeSupply. |

