# <img src="https://images.mindcloud.co/apps/icons/oxa-pay-crypto-payment-gateway_1775854814591.png" alt="OxaPay Crypto Payment Gateway logo" width="28" height="28"> OxaPay Crypto Payment Gateway: Universal API

Accept crypto payments with OxaPay merchant APIs, retrieve payment details, manage static addresses, and read public network and pricing metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oxaPayCryptoPaymentGateway/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://oxapay.com
- **Vendor API docs:** https://docs.oxapay.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Payments](actions/list-payments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oxaPayCryptoPaymentGateway/actions/list-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Accepted Currency List

| Action | Operation | Description |
| --- | --- | --- |
| [List Accepted Currencies](actions/list-accepted-currencies.md) | read | Retrieves accepted currencies from OxaPay. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Invoice](actions/generate-invoice.md) | create | Creates a new invoice in OxaPay. |
| [Generate White Label](actions/generate-white-label.md) | create | Creates a new white-label payment in OxaPay. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from OxaPay. |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from OxaPay. |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [List Prices](actions/list-prices.md) | read | Retrieves prices from OxaPay. |

### Static Address

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Static Address](actions/generate-static-address.md) | create | Creates a new static address in OxaPay. |
| [List Static Addresses](actions/list-static-addresses.md) | read | Retrieves static addresses from OxaPay. |
| [Revoke Static Address](actions/revoke-static-address.md) | delete | Deletes an existing static address from OxaPay. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Status](actions/get-system-status.md) | read | Retrieves system status from OxaPay. |

### Supported Currency Map

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Currencies](actions/list-supported-currencies.md) | read | Retrieves supported currencies from OxaPay. |

### Supported Fiat Currency Map

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Fiat Currencies](actions/list-supported-fiat-currencies.md) | read | Retrieves supported fiat currencies from OxaPay. |

### Supported Network List

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Networks](actions/list-supported-networks.md) | read | Retrieves supported networks from OxaPay. |

