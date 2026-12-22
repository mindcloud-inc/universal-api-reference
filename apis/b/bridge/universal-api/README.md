# <img src="https://images.mindcloud.co/apps/icons/bridge_1774471128492.png" alt="Bridge logo" width="28" height="28"> Bridge: Universal API

Initiate payments and synchronize banking data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bridge/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bridgeapi.io
- **Vendor API docs:** https://docs.bridgeapi.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Providers](actions/list-providers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridge/actions/list-providers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Bridge. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Bridge. |

### Account Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounts Information](actions/get-accounts-information.md) | read | Retrieves account identity information from Bridge. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Production Applications](actions/create-production-applications.md) | create | Creates production applications in Bridge. |

### Authorization Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Authorization Token](actions/create-authorization-token.md) | create | Creates a user authorization token in Bridge. |

### Beneficiary

| Action | Operation | Description |
| --- | --- | --- |
| [List Beneficiaries](actions/list-beneficiaries.md) | read | Retrieves beneficiaries from Bridge. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Bridge. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Bridge. |

### Connect Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connect Session](actions/create-connect-session.md) | create | Creates a connect session in Bridge. |

### Guidance Consent

| Action | Operation | Description |
| --- | --- | --- |
| [Collect User Consent for Guidance Services](actions/collect-user-consent-for-guidance-services.md) | create | Collects user consent for guidance services in Bridge. |
| [Get Financial Guidance Health for User](actions/get-financial-guidance-health-for-user.md) | read | Retrieves financial guidance for a user in Bridge. |

### Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Insights](actions/get-insights.md) | read | Retrieves transaction insights from Bridge. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Item](actions/delete-item.md) | delete | Deletes an item from Bridge. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from Bridge. |
| [List Items](actions/list-items.md) | read | Retrieves items from Bridge. |

### Payment Consent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Consent](actions/create-payment-consent.md) | create | Creates a payment consent in Bridge. |

### Payment Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a payment link in Bridge. |
| [Get Payment Link](actions/get-payment-link.md) | read | Retrieves a payment link from Bridge. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves payment links from Bridge. |
| [Revoke payment link](actions/revoke-payment-link.md) | update | Revokes a payment link in Bridge. |

### Payment Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Request](actions/create-payment-request.md) | create | Creates a payment request in Bridge. |
| [Get Payment Request](actions/get-payment-request.md) | read | Retrieves a payment request from Bridge. |
| [List Payment Requests](actions/list-payment-requests.md) | read | Retrieves payment requests from Bridge. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payout](actions/create-payout.md) | create | Creates a payout in Bridge. |
| [Get Payout](actions/get-payout.md) | read | Retrieves a payout from Bridge. |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts from Bridge. |

### Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Get Provider](actions/get-provider.md) | read | Retrieves a provider from Bridge. |
| [List Providers](actions/list-providers.md) | read | Retrieves supported providers from Bridge. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a refund in Bridge. |
| [Get Refund](actions/get-refund.md) | read | Retrieves a refund from Bridge. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves refunds from Bridge. |

### Stock

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock](actions/get-stock.md) | read | Retrieves a stock from Bridge. |
| [List Stocks](actions/list-stocks.md) | read | Retrieves stocks from Bridge. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Bridge. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Bridge. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a user in Bridge. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Bridge. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Bridge. |
| [List Users](actions/list-users.md) | read | Retrieves users from Bridge. |

### User Management Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Management Session](actions/create-user-management-session.md) | create | Creates a user management session in Bridge. |

