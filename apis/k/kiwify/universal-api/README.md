# <img src="https://images.mindcloud.co/apps/icons/kiwify-logo-png-seeklogo-537186_1773765547319.png" alt="Kiwify logo" width="28" height="28"> Kiwify: Universal API

Kiwify lets creators sell digital products, manage affiliates, monitor sales, payouts, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kiwify/latest
- **Category:** Commerce
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kiwify.com.br
- **Vendor API docs:** https://docs.kiwify.com.br/api-reference/general

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Payouts](actions/list-payouts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/list-payouts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from Kiwify. |

### Affiliate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Affiliate](actions/get-affiliate.md) | read | Retrieves an affiliate from Kiwify. |
| [List Affiliates](actions/list-affiliates.md) | read | Retrieves affiliates from Kiwify. |
| [Update Affiliate](actions/update-affiliate.md) | update | Updates an existing affiliate in Kiwify. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves a balance from Kiwify. |
| [List Balances](actions/list-balances.md) | read | Retrieves balances from Kiwify. |

### Event Participant

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Participants](actions/list-event-participants.md) | read | Retrieves event participants from Kiwify. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payout](actions/create-payout.md) | create | Creates a payout in Kiwify. |
| [Get Payout](actions/get-payout.md) | read | Retrieves a payout from Kiwify. |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts from Kiwify. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Kiwify. |
| [List Products](actions/list-products.md) | read | Retrieves products from Kiwify. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sale](actions/get-sale.md) | read | Retrieves a sale from Kiwify. |
| [List Sales](actions/list-sales.md) | read | Retrieves sales from Kiwify. |

### Sale Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale Refund](actions/create-sale-refund.md) | create | Creates a sale refund in Kiwify. |

### Sale Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Stats](actions/get-sales-stats.md) | read | Retrieves sales statistics from Kiwify. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Kiwify. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Kiwify. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Kiwify. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Kiwify. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Kiwify. |

