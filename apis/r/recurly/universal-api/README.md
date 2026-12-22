# <img src="https://images.mindcloud.co/apps/icons/recurly_1773712042311.png" alt="Recurly logo" width="28" height="28"> Recurly: Universal API

Subscription billing and recurring revenue platform for managing accounts, subscriptions, invoices, transactions, plans, and pricing.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recurly/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://recurly.com/
- **Vendor API docs:** https://recurly.com/developers/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recurly/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [Deactivate Account](actions/deactivate-account.md) | delete |  |
| [Fetch Account](actions/fetch-account.md) | read |  |
| [Fetch Account Balance](actions/fetch-account-balance.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Reactivate Account](actions/reactivate-account.md) | update |  |
| [Update Account](actions/update-account.md) | update |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Invoice](actions/fetch-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Plan](actions/fetch-plan.md) | read |  |
| [List Plans](actions/list-plans.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update |  |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [Fetch Preview Renewal](actions/fetch-preview-renewal.md) | read |  |
| [Fetch Subscription](actions/fetch-subscription.md) | read |  |
| [List Account Subscriptions](actions/list-account-subscriptions.md) | read |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Pause Subscription](actions/pause-subscription.md) | update |  |
| [Reactivate Subscription](actions/reactivate-subscription.md) | update |  |
| [Update Subscription](actions/update-subscription.md) | update |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Transaction](actions/fetch-transaction.md) | read |  |
| [List Transactions](actions/list-transactions.md) | read |  |

