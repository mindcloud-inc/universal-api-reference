# <img src="https://images.mindcloud.co/apps/icons/mercado-pago-notifications_1774555846692.png" alt="Mercado Pago logo" width="28" height="28"> Mercado Pago: Universal API

Production-ready Mercado Pago wrapper centered on notification-topic readbacks and the checkout/payment resources that emit those notifications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mercadoPago/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mercadopago.com/
- **Vendor API docs:** https://www.mercadopago.com.ar/developers/en/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Payment Methods](actions/list-payment-methods.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/list-payment-methods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chargeback](actions/get-chargeback.md) | read | Retrieves a chargeback from Mercado Pago. |

### Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Preference](actions/create-preference.md) | create | Creates a checkout preference in Mercado Pago. |
| [Get Preference](actions/get-preference.md) | read | Retrieves a checkout preference from Mercado Pago. |
| [Search Preferences](actions/search-preferences.md) | read | Finds checkout preferences in Mercado Pago by filter criteria. |
| [Update Preference](actions/update-preference.md) | update | Updates an existing checkout preference in Mercado Pago. |

### Claim

| Action | Operation | Description |
| --- | --- | --- |
| [Get Claim Details](actions/get-claim-details.md) | read | Retrieves claim details from Mercado Pago. |
| [Search Claims](actions/search-claims.md) | read | Finds claims in Mercado Pago by filter criteria. |

### Claim Evidence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Claim Evidence](actions/get-claim-evidence.md) | read | Retrieves claim evidence from Mercado Pago. |

### Claim History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Claim History](actions/get-claim-history.md) | read | Retrieves claim status history from Mercado Pago. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice Data](actions/get-invoice-data.md) | read | Retrieves invoice data from Mercado Pago. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Mercado Pago. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cancellation](actions/create-cancellation.md) | update | Cancels a payment in Mercado Pago. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from Mercado Pago. |
| [Search Payments](actions/search-payments.md) | read | Finds payments in Mercado Pago by filter criteria. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from Mercado Pago. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Merchant Order](actions/get-merchant-order.md) | read | Retrieves a merchant order from Mercado Pago. |
| [Search Merchant Orders](actions/search-merchant-orders.md) | read | Finds merchant orders in Mercado Pago by filter criteria. |
| [Update Merchant Order](actions/update-merchant-order.md) | update | Updates an existing merchant order in Mercado Pago. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a refund in Mercado Pago. |
| [Get Refund](actions/get-refund.md) | read | Retrieves a refund from Mercado Pago. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves refunds for a payment from Mercado Pago. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Search Subscriptions](actions/search-subscriptions.md) | read | Finds subscriptions in Mercado Pago by filter criteria. |

### Subscription Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Search Subscription Plans](actions/search-subscription-plans.md) | read | Finds subscription plans in Mercado Pago by filter criteria. |

