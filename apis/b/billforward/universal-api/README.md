# Billforward: Universal API

Billforward: Manage subscriptions, billing, and customer accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billforward/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.billforward.io/
- **Vendor API docs:** https://app.billforward.net/#/api/docs/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billforward/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in Billforward. |
| [Find Account By Email](actions/find-account-by-email.md) | read | Finds an account in Billforward by email address. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Billforward. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Billforward. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Billforward. |

### Credit Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add Credit To Account](actions/add-credit-to-account.md) | create | Creates a new credit note for a Billforward account. |
| [Get Credit Note](actions/get-credit-note.md) | read | Retrieves a credit note from Billforward. |
| [List Account Credit Notes](actions/list-account-credit-notes.md) | read | Retrieves credit notes for a Billforward account. |
| [List Credit Notes](actions/list-credit-notes.md) | read | Retrieves credit notes from Billforward. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Invoices](actions/list-account-invoices.md) | read | Retrieves invoices for a Billforward account. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Billforward. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Billforward. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from Billforward. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Billforward. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Billforward. |
| [List Products](actions/list-products.md) | read | Retrieves products from Billforward. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves a profile from Billforward. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profiles from Billforward. |
| [List Profiles By Account](actions/list-profiles-by-account.md) | read | Retrieves profiles for a Billforward account. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Billforward. |

