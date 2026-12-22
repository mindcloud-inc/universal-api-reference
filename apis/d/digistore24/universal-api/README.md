# <img src="https://images.mindcloud.co/apps/icons/digistore24_1773241963560.png" alt="Digistore24 logo" width="28" height="28"> Digistore24: Universal API

Manage products, purchases, and affiliates with Digistore24

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/digistore24/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.digistore24.com/en
- **Vendor API docs:** https://dev.digistore24.com/hc/en-us/articles/38492246374673-API-reference-A-Z

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Buy Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Buy URL](actions/create-buy-url.md) | create | Creates a customized buy URL in Digistore24. |
| [List Buy URLs](actions/list-buy-urls.md) | read | Retrieves a list of buy URLs from Digistore24. |

### Buyer

| Action | Operation | Description |
| --- | --- | --- |
| [Update Buyer](actions/update-buyer.md) | update | Updates an existing buyer in Digistore24. |

### Commission

| Action | Operation | Description |
| --- | --- | --- |
| [List Commissions](actions/list-commissions.md) | read | Retrieves a list of commission amounts from Digistore24. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices for a Digistore24 purchase. |

### Payment Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Plan](actions/create-payment-plan.md) | create | Creates a new payment plan in Digistore24. |
| [List Payment Plans](actions/list-payment-plans.md) | read | Retrieves payment plans for a Digistore24 product. |
| [Update Payment Plan](actions/update-payment-plan.md) | update | Updates an existing payment plan in Digistore24. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payout credit notes from Digistore24. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Digistore24. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Digistore24. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Digistore24. |

### Product Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Groups](actions/list-product-groups.md) | read | Retrieves a list of product groups from Digistore24. |
| [Update Product Group](actions/update-product-group.md) | update | Updates an existing product group in Digistore24. |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase](actions/get-purchase.md) | read | Retrieves detailed purchase data from Digistore24. |
| [List Purchases](actions/list-purchases.md) | read | Retrieves a list of purchases from Digistore24. |
| [Refund Partially](actions/refund-partially.md) | update | Partially refunds a payment in Digistore24 while keeping the order status. |
| [Refund Purchase](actions/refund-purchase.md) | update | Refunds all refundable payments for a Digistore24 purchase. |
| [Update Purchase](actions/update-purchase.md) | update | Updates an existing purchase in Digistore24. |

### Rebilling

| Action | Operation | Description |
| --- | --- | --- |
| [Start Rebilling](actions/start-rebilling.md) | update | Resumes rebilling for a Digistore24 purchase. |
| [Stop Rebilling](actions/stop-rebilling.md) | update | Stops rebilling for a Digistore24 purchase. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves payments, returns, and chargebacks from Digistore24. |
| [Refund Transaction](actions/refund-transaction.md) | update | Refunds a payment transaction in Digistore24. |

### Voucher

| Action | Operation | Description |
| --- | --- | --- |
| [List Vouchers](actions/list-vouchers.md) | read | Retrieves a list of voucher codes from Digistore24. |

