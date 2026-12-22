# <img src="https://images.mindcloud.co/apps/icons/crossmint_1775062463098.png" alt="Crossmint logo" width="28" height="28"> Crossmint: Universal API

Create wallets, move stablecoins, and tokenize digital assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crossmint/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.crossmint.com/
- **Vendor API docs:** https://docs.crossmint.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "string"
  }
}'
```

## Actions (36)

### Action Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Status](actions/get-action-status.md) | read | Retrieves action status from Crossmint. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a collection in Crossmint. |
| [Create Collection Idempotent](actions/create-collection-idempotent.md) | create | Creates a collection idempotently in Crossmint. |
| [Get Collection Info](actions/get-collection-info.md) | read | Retrieves collection information from Crossmint. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from Crossmint. |

### Collection Royalties

| Action | Operation | Description |
| --- | --- | --- |
| [Set Royalties](actions/set-royalties.md) | update | Updates collection royalties in Crossmint. |

### Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credential by Credential ID](actions/get-credential-by-credential-id.md) | read | Retrieves a credential from Crossmint by credential ID. |
| [Issue Credential](actions/issue-credential.md) | create | Issues a credential in Crossmint. |
| [Revoke Credential](actions/revoke-credential.md) | delete | Revokes a credential in Crossmint. |

### Credential Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential Template](actions/create-credential-template.md) | create | Creates a credential template in Crossmint. |

### Credential Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential Type with Name](actions/create-credential-type-with-name.md) | create | Creates a credential type with a name in Crossmint. |

### Credential Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Credential](actions/verify-credential.md) | read | Verifies a credential in Crossmint. |

### Delegated Signer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Delegated Signer](actions/create-delegated-signer.md) | create | Creates a delegated signer in Crossmint. |
| [Get Delegated Signer](actions/get-delegated-signer.md) | read | Retrieves a delegated signer from Crossmint. |

### Nft

| Action | Operation | Description |
| --- | --- | --- |
| [Burn NFT](actions/burn-nft.md) | delete | Burns an NFT from Crossmint. |
| [Edit NFT](actions/edit-nft.md) | update | Updates NFT metadata in Crossmint. |
| [Get NFT](actions/get-nft.md) | read | Retrieves NFT status from Crossmint. |
| [List NFTs](actions/list-nfts.md) | read | Retrieves NFTs from a Crossmint collection. |
| [List NFTs from Wallet](actions/list-nfts-from-wallet.md) | read | Retrieves NFTs from a Crossmint wallet. |
| [Mint NFT](actions/mint-nft.md) | create | Mints an NFT in Crossmint. |
| [Mint NFT with ID](actions/mint-nft-with-id.md) | create | Mints an NFT with an ID in Crossmint. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates an order in Crossmint. |

### Project Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves project usage data from Crossmint. |

### Sft

| Action | Operation | Description |
| --- | --- | --- |
| [Mint SFT](actions/mint-sft.md) | create | Mints an SFT in Crossmint. |

### Signature

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signature](actions/create-signature.md) | create | Creates a signature in Crossmint. |
| [Get Signature](actions/get-signature.md) | read | Retrieves a signature from Crossmint. |
| [List Signatures](actions/list-signatures.md) | read | Retrieves signatures from Crossmint. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | Creates a transaction in Crossmint. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Crossmint. |
| [List Wallet Transactions](actions/list-wallet-transactions.md) | read | Retrieves wallet transactions from Crossmint. |

### Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [List Wallet Transfers](actions/list-wallet-transfers.md) | read | Retrieves wallet transfer activity from Crossmint. |
| [Transfer Token](actions/transfer-token.md) | create | Transfers a token from a Crossmint wallet. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Wallet](actions/create-wallet.md) | create | Creates a new wallet in Crossmint. |
| [Get Wallet By Locator](actions/get-wallet-by-locator.md) | read | Retrieves a wallet from Crossmint by locator. |

### Wallet Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Fund Wallet](actions/fund-wallet.md) | create | Funds a wallet in Crossmint. |
| [Get Wallet Balance](actions/get-wallet-balance.md) | read | Retrieves a wallet balance from Crossmint. |

