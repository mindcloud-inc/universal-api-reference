# <img src="https://images.mindcloud.co/apps/icons/favicon-v2_1754337795745.png" alt="ChargeBee logo" width="28" height="28"> ChargeBee: Universal API

Chargebee is a subscription billing and revenue management platform for managing customers, subscriptions, invoices, credit notes, payments, events, products, and catalog data through Chargebee's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chargeBee/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.chargebee.com
- **Vendor API docs:** https://apidocs.chargebee.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (31)

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Virtual Bank Accounts](actions/list-virtual-bank-accounts.md) | read | Retrieves virtual bank accounts from ChargeBee. |

### Business Units

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Entities](actions/list-business-entities.md) | read | Retrieves business entities from ChargeBee. |
| [Retrieve Business Entity](actions/retrieve-business-entity.md) | read | Retrieves a business entity from ChargeBee. |

### Charges

| Action | Operation | Description |
| --- | --- | --- |
| [List Unbilled Charges](actions/list-unbilled-charges.md) | read | Retrieves unbilled charges from ChargeBee. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [List Coupons](actions/list-coupons.md) | read | Retrieves coupons from ChargeBee. |
| [Retrieve Coupon](actions/retrieve-coupon.md) | read | Retrieves a coupon from ChargeBee. |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List Credit Notes](actions/list-credit-notes.md) | read | Retrieves credit notes from ChargeBee. |
| [List Promotional Credits](actions/list-promotional-credits.md) | read | Retrieves promotional credits from ChargeBee. |
| [Retrieve Credit Note](actions/retrieve-credit-note.md) | read | Retrieves a credit note from ChargeBee. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in ChargeBee. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from ChargeBee. |
| [Retrieve Customer](actions/retrieve-customer.md) | read |  |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in ChargeBee. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read |  |
| [Retrieve Event](actions/retrieve-event.md) | read | Retrieves an event from ChargeBee. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from ChargeBee. |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read | Retrieves an invoice from ChargeBee. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Items](actions/list-items.md) | read | Retrieves items from ChargeBee. |
| [Retrieve Item](actions/retrieve-item.md) | read | Retrieves an item from ChargeBee. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [List Usages](actions/list-usages.md) | read | Retrieves usages from ChargeBee. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from ChargeBee. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [List Hosted Pages](actions/list-hosted-pages.md) | read | Retrieves hosted pages from ChargeBee. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Sources](actions/list-payment-sources.md) | read | Retrieves payment sources from ChargeBee. |
| [Retrieve Payment Source](actions/retrieve-payment-source.md) | read | Retrieves a payment source from ChargeBee. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Prices](actions/list-item-prices.md) | read | Retrieves item prices from ChargeBee. |
| [Retrieve Item Price](actions/retrieve-item-price.md) | read | Retrieves an item price from ChargeBee. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [List Quotes](actions/list-quotes.md) | read | Retrieves quotes from ChargeBee. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from ChargeBee. |
| [Retrieve Subscription](actions/retrieve-subscription.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from ChargeBee. |
| [Retrieve Transaction](actions/retrieve-transaction.md) | read | Retrieves a transaction from ChargeBee. |

