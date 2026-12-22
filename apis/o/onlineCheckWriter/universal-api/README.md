# <img src="https://images.mindcloud.co/apps/icons/images-1_1774980115233.png" alt="OnlineCheckWriter logo" width="28" height="28"> OnlineCheckWriter: Universal API

Send payments, print checks, and manage wallets and payees

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onlineCheckWriter/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.onlinecheckwriter.com
- **Vendor API docs:** https://apiv3.onlinecheckwriter.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Wallets](actions/list-wallets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/list-wallets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bank Accounts](actions/create-bank-accounts.md) | create | Creates up to 20 bank accounts in a single request. |
| [Delete Bank Account](actions/delete-bank-account.md) | delete | Deletes an existing bank account. |
| [Get Bank Account](actions/get-bank-account.md) | read | Retrieves details for a specific bank account. |
| [List Bank Accounts](actions/list-bank-accounts.md) | read | Lists bank accounts in the connected OnlineCheckWriter account. |
| [Update Bank Account](actions/update-bank-account.md) | update | Updates an existing bank account. |
| [Validate Routing Number](actions/validate-routing-number.md) | read | Validates a bank routing number. |

### Bank Account Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Bank Account Templates](actions/list-bank-account-templates.md) | read | Lists available check design templates for bank accounts. |

### Check

| Action | Operation | Description |
| --- | --- | --- |
| [Create Check](actions/create-check.md) | create | Creates one or more checks in a single request. |
| [Delete Check](actions/delete-check.md) | delete | Deletes an existing check. |
| [Get Check](actions/get-check.md) | read | Retrieves details for a specific check. |
| [List Checks](actions/list-checks.md) | read | Lists checks in the connected OnlineCheckWriter account. |
| [Mark Check as Cleared](actions/mark-check-as-cleared.md) | update | Marks a specific check as cleared. |
| [Print Checks](actions/print-checks.md) | create | Prints one or more checks using the selected paper type. |
| [Update Check](actions/update-check.md) | update | Updates an existing check. |
| [Void Check](actions/void-check.md) | update | Voids a specific check. |

### Mail Check

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Mail Check Fee](actions/calculate-mail-check-fee.md) | read | Calculates fees for a mail check request. |
| [Create Mail Check](actions/create-mail-check.md) | create | Creates one or more mail checks. |
| [Track Mail Check](actions/track-mail-check.md) | read | Retrieves tracking details for a mailed check. |

### Mail Check Mailing Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Mail Check Mailing Options](actions/list-mail-check-mailing-options.md) | read | Lists available mailing, paper, and insert options for mail checks. |

### Payee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payee](actions/create-payee.md) | create | Creates one or more payees in a single request. |
| [Delete Payee](actions/delete-payee.md) | delete | Deletes an existing payee. |
| [Get Payee](actions/get-payee.md) | read | Retrieves details for a specific payee. |
| [List Payees](actions/list-payees.md) | read | Lists payees in the connected OnlineCheckWriter account. |
| [Update Payee](actions/update-payee.md) | update | Updates an existing payee. |

### Payee Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payee Bank Account](actions/create-payee-bank-account.md) | create | Creates a bank account for a specific payee. |
| [Get Payee Bank Account](actions/get-payee-bank-account.md) | read | Retrieves a specific bank account for a payee. |
| [List Payee Bank Accounts](actions/list-payee-bank-accounts.md) | read | Lists bank accounts for a specific payee. |
| [Update Payee Bank Account](actions/update-payee-bank-account.md) | update | Updates a specific bank account for a payee. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Info](actions/get-payment-info.md) | read | Retrieves the status and details of a specific payment. |
| [Send ACH Payment](actions/send-ach-payment.md) | create | Initiates an ACH payment from a wallet or bank account. |
| [Send Check Mail Payment](actions/send-check-mail-payment.md) | create | Initiates a check mail payment from a wallet. |
| [Send Wire Payment](actions/send-wire-payment.md) | create | Initiates a wire payment from a wallet or bank account. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet](actions/get-wallet.md) | read | Retrieves details for a specific wallet. |
| [List Wallets](actions/list-wallets.md) | read | Lists wallets available in the connected OnlineCheckWriter account. |

### Wallet Funding

| Action | Operation | Description |
| --- | --- | --- |
| [Get ACH Wallet Funding](actions/get-ach-wallet-funding.md) | read | Retrieves the status and details of a specific ACH wallet funding request. |
| [Initiate ACH Wallet Funding](actions/initiate-ach-wallet-funding.md) | create | Initiates ACH funding for a wallet. |
| [List ACH Wallet Funding](actions/list-ach-wallet-funding.md) | read | Lists ACH wallet funding requests. |

### Wallet Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Wallet Transactions](actions/list-wallet-transactions.md) | read | Lists transactions for a specific wallet. |

### Wallet Withdrawal

| Action | Operation | Description |
| --- | --- | --- |
| [Get ACH Withdrawal](actions/get-ach-withdrawal.md) | read | Retrieves the status and details of a specific ACH withdrawal. |
| [Initiate ACH Withdrawal](actions/initiate-ach-withdrawal.md) | create | Initiates an ACH withdrawal from a wallet. |

