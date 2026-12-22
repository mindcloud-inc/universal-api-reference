# <img src="https://images.mindcloud.co/apps/icons/nexiopay_1776873155221.png" alt="Nexiopay logo" width="28" height="28"> Nexiopay: Universal API

Nexiopay provides payment processing, tokenization, terminal, alternative payment method, reporting, and payout APIs for merchants using the Nexio platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nexiopay/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nex.io
- **Vendor API docs:** https://docs.nexiopay.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Who am I](actions/who-am-i.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/who-am-i/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Alternative Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Capture an APM transaction](actions/capture-an-apm-transaction.md) | update |  |
| [Create APM one-time-use token](actions/create-apm-one-time-use-token.md) | create |  |
| [Get APM iframe](actions/get-apm-iframe.md) | read |  |
| [Refund an APM transaction](actions/refund-an-apm-transaction.md) | create |  |
| [Run APM transaction](actions/run-apm-transaction.md) | create |  |
| [View APM transaction async status](actions/view-apm-transaction-async-status.md) | read |  |
| [Void an APM transaction](actions/void-an-apm-transaction.md) | update |  |

### Ecommerce

| Action | Operation | Description |
| --- | --- | --- |
| [Capture a transaction](actions/capture-a-transaction.md) | update |  |
| [Create one-time-use token](actions/create-one-time-use-token.md) | create |  |
| [Delete card tokens](actions/delete-card-tokens.md) | delete |  |
| [Refund a transaction](actions/refund-a-transaction.md) | create |  |
| [Run card transaction](actions/run-card-transaction.md) | create |  |
| [Run card transaction with iframe](actions/run-card-transaction-with-iframe.md) | read |  |
| [Run echeck transaction](actions/run-echeck-transaction.md) | create |  |
| [Run echeck transaction with iframe](actions/run-echeck-transaction-with-iframe.md) | read |  |
| [Save card token](actions/save-card-token.md) | create |  |
| [Save card token with iframe](actions/save-card-token-with-iframe.md) | read |  |
| [Save echeck token](actions/save-echeck-token.md) | create |  |
| [Save echeck token with iframe](actions/save-echeck-token-with-iframe.md) | read |  |
| [Update card token](actions/update-card-token.md) | update |  |
| [View card token details](actions/view-card-token-details.md) | read |  |
| [View card tokens](actions/view-card-tokens.md) | read |  |
| [View currency conversion rates](actions/view-currency-conversion-rates.md) | read |  |
| [View echeck token details](actions/view-echeck-token-details.md) | read |  |
| [View surcharge recommendation](actions/view-surcharge-recommendation.md) | read |  |
| [View transaction async status](actions/view-transaction-async-status.md) | read |  |
| [Void a transaction](actions/void-a-transaction.md) | update |  |

### Merchant Service

| Action | Operation | Description |
| --- | --- | --- |
| [View merchants by ID](actions/view-merchants-by-id.md) | read |  |

### Payouts

| Action | Operation | Description |
| --- | --- | --- |
| [View payouts](actions/view-payouts.md) | read |  |

### Recipients

| Action | Operation | Description |
| --- | --- | --- |
| [View recipients](actions/view-recipients.md) | read |  |

### Retail

| Action | Operation | Description |
| --- | --- | --- |
| [Create simple login](actions/create-simple-login.md) | create |  |
| [Deregister terminal](actions/deregister-terminal.md) | delete |  |
| [Pair terminal](actions/pair-terminal.md) | create |  |
| [Process transaction from terminal](actions/process-transaction-from-terminal.md) | create |  |
| [Register terminal](actions/register-terminal.md) | create |  |
| [View terminal list](actions/view-terminal-list.md) | read |  |
| [View terminal transaction status](actions/view-terminal-transaction-status.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [View transaction by payment ID](actions/view-transaction-by-payment-id.md) | read |  |
| [View transactions](actions/view-transactions.md) | read |  |

### User Management

| Action | Operation | Description |
| --- | --- | --- |
| [Who am I](actions/who-am-i.md) | read |  |

