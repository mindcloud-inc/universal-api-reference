# <img src="https://images.mindcloud.co/apps/icons/truelayer-square-icon_1776801414082.png" alt="TrueLayer logo" width="28" height="28"> TrueLayer: Universal API

TrueLayer API integration for sandbox payments, merchant accounts, mandates, payment links, payment providers, Data API account/card access, and verification.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trueLayer/latest
- **Actions:** 63
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://truelayer.com
- **Vendor API docs:** https://docs.truelayer.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Merchant Accounts](actions/list-merchant-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/list-merchant-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (63)

### Account Details Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify France Account Details](actions/verify-france-account-details.md) | create | Verifies French account details in TrueLayer. |

### Account Holder Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Holder Verification](actions/create-account-holder-verification.md) | create | Creates an account holder verification in TrueLayer. |
| [Get Account Holder Verification](actions/get-account-holder-verification.md) | read | Retrieves an account holder verification from TrueLayer. |
| [Verify Account Holder Name](actions/verify-account-holder-name.md) | create | Verifies an account holder name in TrueLayer. |

### Bank Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Bank Lookup](actions/bank-lookup.md) | read | Looks up bank details in TrueLayer. |

### Data Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Account](actions/get-data-account.md) | read | Retrieves a data account from TrueLayer. |
| [List Data Accounts](actions/list-data-accounts.md) | read | Retrieves data accounts from TrueLayer. |

### Data Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Account Balance](actions/get-data-account-balance.md) | read | Retrieves a data account balance from TrueLayer. |

### Data Account Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Account Transactions](actions/get-data-account-transactions.md) | read | Retrieves data account transactions from TrueLayer. |

### Data Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Card](actions/get-data-card.md) | read | Retrieves a data card from TrueLayer. |
| [List Data Cards](actions/list-data-cards.md) | read | Retrieves data cards from TrueLayer. |

### Data Card Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Card Balance](actions/get-data-card-balance.md) | read | Retrieves a data card balance from TrueLayer. |

### Data Card Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Card Transactions](actions/get-data-card-transactions.md) | read | Retrieves data card transactions from TrueLayer. |

### Data Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Info](actions/get-data-info.md) | read | Retrieves Data API user info from TrueLayer. |

### Data Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Providers](actions/get-data-providers.md) | read | Retrieves data providers from TrueLayer. |

### Direct Debit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Account Direct Debits](actions/get-data-account-direct-debits.md) | read | Retrieves data account direct debits from TrueLayer. |

### Legacy Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Legacy Get Payment](actions/legacy-get-payment.md) | read | Retrieves a legacy payment from TrueLayer. |
| [Legacy Initiate Payment](actions/legacy-initiate-payment.md) | create | Initiates a legacy payment in TrueLayer. |
| [Legacy Submit Embedded Payment Step](actions/legacy-submit-embedded-payment-step.md) | update | Submits a legacy embedded payment step in TrueLayer. |

### Legacy Payment Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Legacy List Payment Providers](actions/legacy-list-payment-providers.md) | read | Retrieves legacy payment providers from TrueLayer. |

### Mandate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mandate](actions/create-mandate.md) | create | Creates a mandate in TrueLayer. |
| [Get Mandate](actions/get-mandate.md) | read | Retrieves a mandate from TrueLayer. |
| [List Mandates](actions/list-mandates.md) | read | Retrieves mandates from TrueLayer. |
| [Revoke Mandate](actions/revoke-mandate.md) | delete | Revokes a mandate in TrueLayer. |

### Mandate Authorization Action

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Mandate Consent](actions/submit-mandate-consent.md) | create | Submits mandate consent in TrueLayer. |
| [Submit Mandate Provider Selection](actions/submit-mandate-provider-selection.md) | create | Submits mandate provider selection in TrueLayer. |

### Mandate Authorization Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Start Mandate Authorization Flow](actions/start-mandate-authorization-flow.md) | create | Starts a mandate authorization flow in TrueLayer. |

### Mandate Constraints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mandate Constraints](actions/get-mandate-constraints.md) | read | Retrieves mandate constraints from TrueLayer. |

### Mandate Funds

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Mandate Funds](actions/confirm-mandate-funds.md) | read | Confirms mandate funds in TrueLayer. |

### Merchant Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Merchant Account](actions/get-merchant-account.md) | read | Retrieves a merchant account from TrueLayer. |
| [List Merchant Accounts](actions/list-merchant-accounts.md) | read | Retrieves merchant accounts from TrueLayer. |

### Merchant Account Sweeping

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Merchant Account Sweeping](actions/disable-merchant-account-sweeping.md) | delete | Disables merchant account sweeping in TrueLayer. |
| [Get Merchant Account Sweeping](actions/get-merchant-account-sweeping.md) | read | Retrieves merchant account sweeping from TrueLayer. |
| [Set Merchant Account Sweeping](actions/set-merchant-account-sweeping.md) | update | Sets merchant account sweeping in TrueLayer. |

### Merchant Account Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Merchant Account Transactions](actions/get-merchant-account-transactions.md) | read | Retrieves merchant account transactions from TrueLayer. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Payment](actions/cancel-payment.md) | update | Cancels a payment in TrueLayer. |
| [Create Payment](actions/create-payment.md) | create | Creates a payment in TrueLayer. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from TrueLayer. |
| [Get Payment Link Payments](actions/get-payment-link-payments.md) | read | Retrieves payments for a TrueLayer payment link. |
| [Save Payment User Account](actions/save-payment-user-account.md) | update | Saves a payment user account in TrueLayer. |

### Payment Authorization Action

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Payment Branch Selection](actions/submit-payment-branch-selection.md) | create | Submits payment branch selection in TrueLayer. |
| [Submit Payment Consent](actions/submit-payment-consent.md) | create | Submits payment consent in TrueLayer. |
| [Submit Payment Form](actions/submit-payment-form.md) | create | Submits a payment authorization form in TrueLayer. |
| [Submit Payment Provider Selection](actions/submit-payment-provider-selection.md) | create | Submits payment provider selection in TrueLayer. |
| [Submit Payment Scheme Selection](actions/submit-payment-scheme-selection.md) | create | Submits payment scheme selection in TrueLayer. |
| [Submit Payment User Account Selection](actions/submit-payment-user-account-selection.md) | create | Submits payment user account selection in TrueLayer. |

### Payment Authorization Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Start Payment Authorization Flow](actions/start-payment-authorization-flow.md) | create | Starts a payment authorization flow in TrueLayer. |

### Payment Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a payment link in TrueLayer. |
| [Get Payment Link](actions/get-payment-link.md) | read | Retrieves a payment link from TrueLayer. |

### Payment Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Provider](actions/get-payment-provider.md) | read | Retrieves a payment provider from TrueLayer. |
| [Search Payment Providers](actions/search-payment-providers.md) | read | Searches payment providers in TrueLayer. |

### Payment Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Refund](actions/create-payment-refund.md) | create | Creates a payment refund in TrueLayer. |
| [Get Payment Refund](actions/get-payment-refund.md) | read | Retrieves a payment refund from TrueLayer. |
| [Get Payment Refunds](actions/get-payment-refunds.md) | read | Retrieves payment refunds from TrueLayer. |

### Payment Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Merchant Account Payment Sources](actions/get-merchant-account-payment-sources.md) | read | Retrieves merchant account payment sources from TrueLayer. |

### Payments Provider Return

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Payments Provider Return Parameters](actions/submit-payments-provider-return-parameters.md) | create | Submits payment provider return parameters in TrueLayer. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payout](actions/create-payout.md) | create | Creates a payout in TrueLayer. |
| [Get Payout](actions/get-payout.md) | read | Retrieves a payout from TrueLayer. |

### Payout Authorization Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payout Authorization Flow](actions/get-payout-authorization-flow.md) | read | Retrieves a payout authorization flow from TrueLayer. |
| [Start Payout Authorization Flow](actions/start-payout-authorization-flow.md) | create | Starts a payout authorization flow in TrueLayer. |

### Signup Plus Account Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signup Plus Accounts](actions/get-signup-plus-accounts.md) | read | Retrieves Signup+ accounts from TrueLayer. |

### Signup Plus Mandate Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signup Plus Mandate Data](actions/get-signup-plus-mandate-data.md) | read | Retrieves Signup+ mandate data from TrueLayer. |

### Standing Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Account Standing Orders](actions/get-data-account-standing-orders.md) | read | Retrieves data account standing orders from TrueLayer. |

