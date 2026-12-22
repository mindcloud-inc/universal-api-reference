# <img src="https://images.mindcloud.co/apps/icons/payfunnels_1773856107928.png" alt="Payfunnels logo" width="28" height="28"> Payfunnels: Universal API

Collect payments, create payment links, and manage subscriptions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/payfunnels/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.payfunnels.com
- **Vendor API docs:** https://api.payfunnels.com/api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Payments](actions/list-payments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payfunnels/actions/list-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Payment Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Plan Payment Link](actions/create-custom-plan-payment-link.md) | create | Creates a custom plan payment link in Payfunnels. |
| [Create One-Time Payment Link](actions/create-one-time-payment-link.md) | create | Creates a one-time payment link in Payfunnels. |
| [Create Pay What You Want Payment Link](actions/create-pay-what-you-want-payment-link.md) | create | Creates a pay-what-you-want payment link in Payfunnels. |
| [Create Payment Plan Payment Link](actions/create-payment-plan-payment-link.md) | create | Creates a payment plan link in Payfunnels. |
| [Create Recurring Payment Link](actions/create-recurring-payment-link.md) | create | Creates a recurring payment link in Payfunnels. |
| [Get Payment Link](actions/get-payment-link.md) | read | Retrieves a payment link from Payfunnels by ID. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves a list of payment links from Payfunnels. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from Payfunnels by ID. |
| [List Payments](actions/list-payments.md) | read | Retrieves a list of payments from Payfunnels. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Refund Payment](actions/refund-payment.md) | update | Updates a payment by refunding it in Payfunnels. |

### Setup Fee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Setup Fee](actions/create-setup-fee.md) | create | Creates a new setup fee in Payfunnels. |
| [Delete Setup Fee](actions/delete-setup-fee.md) | delete | Deletes an existing setup fee from Payfunnels. |
| [Get Setup Fee](actions/get-setup-fee.md) | read | Retrieves a setup fee from Payfunnels by ID. |
| [List Setup Fees](actions/list-setup-fees.md) | read | Retrieves a list of setup fees from Payfunnels. |
| [Update Setup Fee](actions/update-setup-fee.md) | update | Updates an existing setup fee in Payfunnels. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Updates a subscription by cancelling it in Payfunnels. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Payfunnels by ID. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves a list of subscriptions from Payfunnels. |
| [Pause Subscription](actions/pause-subscription.md) | update | Updates a subscription by pausing it in Payfunnels. |
| [Resume Subscription](actions/resume-subscription.md) | update | Updates a subscription by resuming it in Payfunnels. |

