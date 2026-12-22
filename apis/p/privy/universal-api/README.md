# <img src="https://images.mindcloud.co/apps/icons/0x0_1776713651449.png" alt="Privy logo" width="28" height="28"> Privy: Universal API

Privy provides authentication, embedded wallet, wallet management, user management, policy control, transaction, and account APIs for apps built on crypto rails.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/privy/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.privy.io/
- **Vendor API docs:** https://docs.privy.io/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Condition Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create Condition Set](actions/create-condition-set.md) | create | Creates a new condition set in Privy. |
| [Get Condition Set](actions/get-condition-set.md) | read | Retrieves a condition set from Privy. |
| [Update Condition Set](actions/update-condition-set.md) | update | Updates an existing condition set in Privy. |

### Condition Set Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Condition Set Items](actions/create-condition-set-items.md) | create | Creates items in a Privy condition set. |
| [List Condition Set Items](actions/list-condition-set-items.md) | read | Retrieves items from a Privy condition set. |

### Embedded Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Embedded Wallet](actions/create-user-embedded-wallet.md) | create | Creates an embedded wallet for a Privy user. |

### Intent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Intent](actions/get-intent.md) | read | Retrieves an intent from Privy by ID. |
| [List Intents](actions/list-intents.md) | read | Retrieves a list of intents from Privy. |

### Key Quorum

| Action | Operation | Description |
| --- | --- | --- |
| [Create Key Quorum](actions/create-key-quorum.md) | create | Creates a new key quorum in Privy. |
| [Get Key Quorum](actions/get-key-quorum.md) | read | Retrieves a key quorum from Privy. |
| [Update Key Quorum](actions/update-key-quorum.md) | update | Updates an existing key quorum in Privy. |

### Linked Account

| Action | Operation | Description |
| --- | --- | --- |
| [Unlink User Account](actions/unlink-user-account.md) | delete | Unlinks a linked account from a Privy user. |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Create Policy](actions/create-policy.md) | create | Creates a new policy in Privy. |
| [Delete Policy](actions/delete-policy.md) | delete | Deletes an existing policy from Privy. |
| [Get Policy](actions/get-policy.md) | read | Retrieves a policy from Privy by ID. |
| [Update Policy](actions/update-policy.md) | update | Updates an existing policy in Privy. |

### Policy Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Policy Rule](actions/create-policy-rule.md) | create | Creates a new rule for a Privy policy. |
| [Delete Policy Rule](actions/delete-policy-rule.md) | delete | Deletes a rule from a Privy policy. |
| [Get Policy Rule](actions/get-policy-rule.md) | read | Retrieves a rule from a Privy policy. |
| [Update Policy Rule](actions/update-policy-rule.md) | update | Updates a rule in a Privy policy. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Privy by ID. |
| [Get Transaction By Reference ID](actions/get-transaction-by-reference-id.md) | read | Finds transactions in Privy by reference ID. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Privy. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Privy by ID. |
| [Get User By Custom Auth ID](actions/get-user-by-custom-auth-id.md) | read | Finds a user in Privy by custom auth ID. |
| [Get User By Email](actions/get-user-by-email.md) | read | Finds a user in Privy by email address. |
| [Get User By Phone Number](actions/get-user-by-phone-number.md) | read | Finds a user in Privy by phone number. |
| [Get User By Wallet Address](actions/get-user-by-wallet-address.md) | read | Finds a user in Privy by wallet address. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Privy. |
| [Search Users](actions/search-users.md) | read | Finds users in Privy by search term. |
| [Set User Custom Metadata](actions/set-user-custom-metadata.md) | update | Updates custom metadata for a user in Privy. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Wallet](actions/create-wallet.md) | create | Creates a new wallet in Privy. |
| [Create Wallets In Batch](actions/create-wallets-in-batch.md) | create | Creates multiple new wallets in Privy. |
| [Get Wallet](actions/get-wallet.md) | read | Retrieves a wallet from Privy by ID. |
| [Get Wallet By Address](actions/get-wallet-by-address.md) | read | Finds a wallet in Privy by address. |
| [List Wallets](actions/list-wallets.md) | read | Retrieves a list of wallets from Privy. |
| [Update Wallet](actions/update-wallet.md) | update | Updates an existing wallet in Privy. |

### Wallet Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Balance](actions/get-wallet-balance.md) | read | Retrieves a wallet balance from Privy. |

### Wallet Session Key

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate Wallet](actions/authenticate-wallet.md) | create | Authenticates a wallet session in Privy. |

### Wallet Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Wallet Transactions](actions/list-wallet-transactions.md) | read | Retrieves transactions for a wallet from Privy. |

