# <img src="https://images.mindcloud.co/apps/icons/order-sender_1775734331251.png" alt="Order Sender logo" width="28" height="28"> Order Sender: Universal API

Order Sender Business API wrapper for exporting, importing, and deleting business data such as orders, products, customers, suppliers, discounts, quotes, and price lists.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/orderSender/latest
- **Category:** Commerce
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.ordersender.com/
- **Vendor API docs:** https://developer.ordersender.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Connection](actions/verify-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderSender/actions/verify-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Commission

| Action | Operation | Description |
| --- | --- | --- |
| [Import Commissions](actions/import-commissions.md) | create | Imports commission records into Order Sender. |
| [List Commissions](actions/list-commissions.md) | read | Retrieves commission records from Order Sender. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Connection](actions/verify-connection.md) | read | Retrieves Order Sender account status and API access validity. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Customers](actions/delete-customers.md) | delete | Deletes customer records from Order Sender. |
| [Import Customers](actions/import-customers.md) | create | Imports customer records into Order Sender. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from Order Sender. |

### Customer Payment Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Import Customer Payment Conditions](actions/import-customer-payment-conditions.md) | create | Imports customer payment conditions into Order Sender. |
| [List Customer Payment Conditions](actions/list-customer-payment-conditions.md) | read | Retrieves customer payment conditions from Order Sender. |

### Discount

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Discounts](actions/delete-discounts.md) | delete | Deletes discount records from Order Sender. |
| [Import Discounts](actions/import-discounts.md) | create | Imports discount records into Order Sender. |
| [List Discounts](actions/list-discounts.md) | read | Retrieves discount records from Order Sender. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves sales orders from Order Sender. |

### Payment Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Payment Conditions](actions/delete-payment-conditions.md) | delete | Deletes payment conditions from Order Sender. |
| [Import Payment Conditions](actions/import-payment-conditions.md) | create | Imports payment conditions into Order Sender. |
| [List Payment Conditions](actions/list-payment-conditions.md) | read | Retrieves payment conditions from Order Sender. |

### Price List

| Action | Operation | Description |
| --- | --- | --- |
| [Import Price Lists](actions/import-price-lists.md) | create | Imports price lists into Order Sender. |
| [List Price Lists](actions/list-price-lists.md) | read | Retrieves price lists from Order Sender. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Products](actions/delete-products.md) | delete | Deletes product records from Order Sender. |
| [Import Products](actions/import-products.md) | create | Imports product records into Order Sender. |
| [List Products](actions/list-products.md) | read | Retrieves product records from Order Sender. |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Prospects](actions/delete-prospects.md) | delete | Deletes prospect records from Order Sender. |
| [Import Prospects](actions/import-prospects.md) | create | Imports prospect records into Order Sender. |
| [List Prospects](actions/list-prospects.md) | read | Retrieves prospect records from Order Sender. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [List Quotes](actions/list-quotes.md) | read | Retrieves sales quotes from Order Sender. |

### Secondary Address

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Secondary Addresses](actions/delete-secondary-addresses.md) | delete | Deletes secondary addresses from Order Sender. |
| [Import Secondary Addresses](actions/import-secondary-addresses.md) | create | Imports secondary addresses into Order Sender. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Import Suppliers](actions/import-suppliers.md) | create | Imports supplier records into Order Sender. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves supplier records from Order Sender. |

