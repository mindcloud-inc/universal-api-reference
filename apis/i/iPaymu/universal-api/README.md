# <img src="https://images.mindcloud.co/apps/icons/id-m3sl-fd-s-logos_1776885620060.png" alt="iPaymu logo" width="28" height="28"> iPaymu: Universal API

Accept payments and manage balances and payment transactions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iPaymu/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ipaymu.com
- **Vendor API docs:** https://ipaymu.com/api-collection/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Balance](actions/check-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/check-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Check Balance](actions/check-balance.md) | read | Check your iPaymu account balance. |

### Coverage Area

| Action | Operation | Description |
| --- | --- | --- |
| [Get COD Coverage Area](actions/get-cod-coverage-area.md) | read | Check whether a location is covered by iPaymu cash-on-delivery service. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Direct Payment](actions/create-direct-payment.md) | create | Create a direct payment and return the payment details for the selected channel. |
| [Create Redirect Payment](actions/create-redirect-payment.md) | create | Create a payment session that redirects the buyer to the iPaymu payment page. |

### Payment Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Channels](actions/list-payment-channels.md) | read | List available iPaymu payment channels. |

### Pickup Request

| Action | Operation | Description |
| --- | --- | --- |
| [Request COD Pickup](actions/request-cod-pickup.md) | create | Create an iPaymu cash-on-delivery pickup request. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Track COD Shipment](actions/track-cod-shipment.md) | read | Track the status of an iPaymu cash-on-delivery shipment. |

### Shipping Label

| Action | Operation | Description |
| --- | --- | --- |
| [Download COD Label](actions/download-cod-label.md) | read | Download the shipping label for an iPaymu cash-on-delivery transaction. |

### Shipping Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate COD Shipping](actions/calculate-cod-shipping.md) | read | Calculate shipping costs for an iPaymu cash-on-delivery shipment. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Check Transaction](actions/check-transaction.md) | read | Get realtime details and status for an iPaymu transaction. |
| [List Transaction History](actions/list-transaction-history.md) | read | List your iPaymu transaction history. |

