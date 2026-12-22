# <img src="https://images.mindcloud.co/apps/icons/paytabs-icon_1776695922987.png" alt="PayTabs logo" width="28" height="28"> PayTabs: Universal API

PayTabs PT2 payment gateway app for creating payment requests, managing transactions, tokenizing cards, and managing invoices in the global test environment.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/payTabs/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 58
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://paytabs.com
- **Vendor API docs:** https://docs.paytabs.com/manuals/PT-API-Endpoints/Introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Transaction by Reference](actions/query-transaction-by-reference.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/query-transaction-by-reference/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tran_ref": "string"
  }
}'
```

## Actions (58)

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Invoice](actions/cancel-invoice.md) | update |  |
| [Cancel Invoice by Path](actions/cancel-invoice-by-path.md) | update |  |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Create Invoice with Payment Methods](actions/create-invoice-with-payment-methods.md) | create |  |
| [Create Tokenized Invoice](actions/create-tokenized-invoice.md) | create |  |
| [Download Invoice PDF](actions/download-invoice-pdf.md) | read |  |
| [Get Invoice Status](actions/get-invoice-status.md) | read |  |
| [Get Invoice Status by Path](actions/get-invoice-status-by-path.md) | read |  |
| [Mark Invoice as Paid](actions/mark-invoice-as-paid.md) | update |  |
| [Search Invoices](actions/search-invoices.md) | read |  |
| [Send Invoice SMS](actions/send-invoice-sms.md) | update |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create ADCB TouchPoints Payment Page](actions/create-adcb-touchpoints-payment-page.md) | create |  |
| [Create Alternate Currency Payment Page](actions/create-alternate-currency-payment-page.md) | create |  |
| [Create Aman Payment Page](actions/create-aman-payment-page.md) | create |  |
| [Create Donation Payment Page](actions/create-donation-payment-page.md) | create |  |
| [Create Framed Hosted Payment Page](actions/create-framed-hosted-payment-page.md) | create |  |
| [Create Halan Payment Page](actions/create-halan-payment-page.md) | create |  |
| [Create Hosted Payment Page](actions/create-hosted-payment-page.md) | create |  |
| [Create Hosted Payment Page with Card Approval](actions/create-hosted-payment-page-with-card-approval.md) | create |  |
| [Create Hosted Payment Page with Card Discounts Amount](actions/create-hosted-payment-page-with-card-discounts-amount.md) | create |  |
| [Create Hosted Payment Page with Card Discounts Percent and Flat Amount](actions/create-hosted-payment-page-with-card-discounts-percent-and-flat-amount.md) | create |  |
| [Create Hosted Payment Page with Card Filter](actions/create-hosted-payment-page-with-card-filter.md) | create |  |
| [Create Hosted Payment Page with Custom Parameters](actions/create-hosted-payment-page-with-custom-parameters.md) | create |  |
| [Create Hosted Payment Page with Hidden Shipping](actions/create-hosted-payment-page-with-hidden-shipping.md) | create |  |
| [Create Hosted Payment Page with iFrame PostMessage](actions/create-hosted-payment-page-with-iframe-post-message.md) | create |  |
| [Create Hosted Payment Page with Invoice](actions/create-hosted-payment-page-with-invoice.md) | create |  |
| [Create Hosted Payment Page with Theme](actions/create-hosted-payment-page-with-theme.md) | create |  |
| [Create Hosted Payment Page with Token Info](actions/create-hosted-payment-page-with-token-info.md) | create |  |
| [Create KNET Payment Page](actions/create-knet-payment-page.md) | create |  |
| [Create Managed Form Payment](actions/create-managed-form-payment.md) | create |  |
| [Create MOTO Non-3DS Non-CVV Payment](actions/create-moto-non3ds-non-cvv-payment.md) | create |  |
| [Create MOTO Non-3DS Payment](actions/create-moto-non3ds-payment.md) | create |  |
| [Create Optional Tokenizing Hosted Payment Page](actions/create-optional-tokenizing-hosted-payment-page.md) | create |  |
| [Create Own Form Payment](actions/create-own-form-payment.md) | create |  |
| [Create PayPal Payment Page](actions/create-paypal-payment-page.md) | create |  |
| [Create Recurring Payment](actions/create-recurring-payment.md) | create |  |
| [Create Sadad Split Payout Payment Request](actions/create-sadad-split-payout-payment-request.md) | create |  |
| [Create Tabby Payment Page](actions/create-tabby-payment-page.md) | create |  |
| [Create Tamara Payment Page](actions/create-tamara-payment-page.md) | create |  |
| [Create Token-Based Payment](actions/create-token-based-payment.md) | create |  |
| [Create Token-Based Payment with Token Info](actions/create-token-based-payment-with-token-info.md) | create |  |
| [Create Tokenizing Hosted Payment Page](actions/create-tokenizing-hosted-payment-page.md) | create |  |
| [Query Shopify Transaction by Reference](actions/query-shopify-transaction-by-reference.md) | read |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Token](actions/delete-token.md) | delete |  |
| [Get Token Status](actions/get-token-status.md) | read |  |
| [Tokenize Card](actions/tokenize-card.md) | create |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Apple Pay Payment](actions/create-apple-pay-payment.md) | create |  |
| [Create MOTO Payment](actions/create-moto-payment.md) | create |  |
| [Create Sadad Payment Request](actions/create-sadad-payment-request.md) | create |  |
| [Create Samsung Pay Payment](actions/create-samsung-pay-payment.md) | create |  |
| [Extend Authorization](actions/extend-authorization.md) | update |  |
| [Sadad Inquiry](actions/sadad-inquiry.md) | read |  |
| [ValU Inquiry](actions/valu-inquiry.md) | read |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Transaction](actions/capture-transaction.md) | update |  |
| [Query Transaction by Cart ID](actions/query-transaction-by-cart-id.md) | read |  |
| [Query Transaction by Reference](actions/query-transaction-by-reference.md) | read |  |
| [Refund Transaction](actions/refund-transaction.md) | update |  |
| [Void Transaction](actions/void-transaction.md) | update |  |

