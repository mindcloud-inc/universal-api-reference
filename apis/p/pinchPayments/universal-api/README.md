# <img src="https://images.mindcloud.co/apps/icons/pinch-payments_1774369511989.png" alt="Pinch Payments logo" width="28" height="28"> Pinch Payments: Universal API

Manage merchants, payers, payments, payment links, refunds, events, and related payment operations in Pinch Payments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pinchPayments/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getpinch.com.au/
- **Vendor API docs:** https://docs.getpinch.com.au/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Merchant](actions/get-merchant.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/get-merchant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a payment link in Pinch Payments. |
| [Delete Payment Link](actions/delete-payment-link.md) | delete | Deletes a payment link from Pinch Payments. |
| [Get Payment Link](actions/get-payment-link.md) | read | Retrieves a payment link from Pinch Payments. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves payment links from Pinch Payments. |
| [List Payment Links for Payer](actions/list-payment-links-for-payer.md) | read | Retrieves payment links for a payer from Pinch Payments. |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Merchant](actions/get-merchant.md) | read | Retrieves your merchant details from Pinch Payments. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Payer](actions/create-or-update-payer.md) | create | Creates or updates a payer in Pinch Payments. |
| [Delete Payer](actions/delete-payer.md) | delete | Deletes an existing payer from Pinch Payments. |
| [Get Payer](actions/get-payer.md) | read | Retrieves a payer from Pinch Payments. |
| [List Payers](actions/list-payers.md) | read | Retrieves payers from Pinch Payments. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Pinch Payments. |
| [List Events](actions/list-events.md) | read | Retrieves events from Pinch Payments. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Source](actions/create-payment-source.md) | create | Creates a payment source in Pinch Payments. |
| [Delete Payment Source](actions/delete-payment-source.md) | delete | Deletes a payment source from Pinch Payments. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Payment](actions/create-or-update-payment.md) | create | Creates or updates a scheduled payment in Pinch Payments. |
| [Create Realtime Payment](actions/create-realtime-payment.md) | create | Creates a realtime payment in Pinch Payments. |
| [Delete Payment](actions/delete-payment.md) | delete | Deletes an existing payment from Pinch Payments. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from Pinch Payments. |
| [List Payments for Payer](actions/list-payments-for-payer.md) | read | Retrieves payments for a payer from Pinch Payments. |
| [List Processed Payments](actions/list-processed-payments.md) | read | Retrieves processed payments from Pinch Payments. |
| [List Scheduled Payments](actions/list-scheduled-payments.md) | read | Retrieves scheduled payments from Pinch Payments. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a refund in Pinch Payments. |
| [Get Refund](actions/get-refund.md) | read | Retrieves a refund from Pinch Payments. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves refunds from Pinch Payments. |

