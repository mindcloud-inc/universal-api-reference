# <img src="https://images.mindcloud.co/apps/icons/open-sea-icon-square_1776188318686.png" alt="OpenSea logo" width="28" height="28"> OpenSea: Universal API

OpenSea marketplace API for collections, NFTs, events, orders, listings, offers, drops, search, and token data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openSea/latest
- **Category:** Commerce
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://opensea.io
- **Vendor API docs:** https://docs.opensea.io/reference/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Supported Chains Catalog](actions/get-chains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-chains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get OpenSea Account Profile](actions/get-account.md) | read | Retrieves an OpenSea account profile. |
| [Resolve Account Identifier](actions/resolve-account.md) | read | Resolves an OpenSea account identifier. |

### Chain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supported Chains Catalog](actions/get-chains.md) | read | Retrieves supported chains from OpenSea. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Single Collection](actions/get-collection.md) | read | Retrieves a collection from OpenSea. |
| [Get Collection Stats](actions/get-collection-stats.md) | read | Retrieves collection stats from OpenSea. |
| [Get Collection By NFT](actions/get-nft-collection.md) | read | Retrieves an NFT's collection from OpenSea. |
| [Get Top Collections](actions/get-top-collections.md) | read | Retrieves top collections from OpenSea. |
| [Get Trending Collections](actions/get-trending-collections.md) | read | Retrieves trending collections from OpenSea. |
| [Get Multiple Collections](actions/list-collections.md) | read | Retrieves collections from OpenSea. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contract](actions/get-contract.md) | read | Retrieves a contract from OpenSea. |

### Drop

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drop By Collection Slug](actions/get-drop-by-slug.md) | read | Retrieves a drop from OpenSea. |
| [Get Drops](actions/get-drops.md) | read | Retrieves drops from OpenSea. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Events](actions/list-events.md) | read | Retrieves events from OpenSea. |
| [Get Events By Account](actions/list-events-by-account.md) | read | Retrieves events for an OpenSea account. |
| [Get Events By Collection](actions/list-events-by-collection.md) | read | Retrieves events for an OpenSea collection. |
| [Get Events By NFT](actions/list-events-by-nft.md) | read | Retrieves events for an NFT in OpenSea. |

### Listing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Best Listing By NFT](actions/get-best-listing-nft.md) | read | Retrieves the best listing for an NFT in OpenSea. |
| [Get Best Listings By Collection](actions/get-best-listings-collection.md) | read | Retrieves best listings for an OpenSea collection. |
| [Get Listings](actions/get-listings.md) | read |  |
| [Get All Listings By Collection](actions/list-listings-collection-all.md) | read | Retrieves all listings for an OpenSea collection. |
| [Create Listing](actions/post-listing.md) | create | Creates a listing in OpenSea. |

### Listing Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Fulfill Listing](actions/generate-listing-fulfillment-data-v2.md) | read | Retrieves listing fulfillment data from OpenSea. |

### Mint Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Build Mint Transaction Data For Drop](actions/build-drop-mint-transaction.md) | read | Builds mint transaction data for an OpenSea drop. |

### Nft

| Action | Operation | Description |
| --- | --- | --- |
| [Get NFT](actions/get-nft.md) | read | Retrieves an NFT from OpenSea. |
| [Get NFT Metadata](actions/get-nft-metadata.md) | read | Retrieves NFT metadata from OpenSea. |
| [Get NFTs By Account](actions/get-nfts-by-account.md) | read | Retrieves NFTs owned by an OpenSea account. |
| [Get NFTs By Collection](actions/get-nfts-by-collection.md) | read | Retrieves NFTs in an OpenSea collection. |
| [Get NFTs By Contract](actions/get-nfts-by-contract.md) | read | Retrieves NFTs for a contract in OpenSea. |
| [Refresh NFT Metadata](actions/refresh-nft-metadata.md) | update | Refreshes NFT metadata in OpenSea. |
| [Validate NFT Metadata](actions/validate-nft-metadata.md) | update | Validates NFT metadata in OpenSea. |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Best Offer By NFT](actions/get-best-offer-nft.md) | read | Retrieves the best offer for an NFT in OpenSea. |
| [Get Item Offers](actions/get-offers.md) | read |  |
| [Get Offers By Collection](actions/get-offers-collection.md) | read | Retrieves offers for an OpenSea collection. |
| [Get Offers By Trait](actions/get-offers-collection-trait.md) | read | Retrieves offers for a trait in OpenSea. |
| [Get Offers By NFT](actions/get-offers-nft.md) | read | Retrieves offers for an NFT in OpenSea. |
| [Get All Offers By Collection](actions/list-offers-collection-all.md) | read | Retrieves all offers for an OpenSea collection. |
| [Create Criteria Offer](actions/post-criteria-offer-v2.md) | create | Creates a criteria offer in OpenSea. |
| [Create Item Offer](actions/post-offer.md) | create | Creates an item offer in OpenSea. |

### Offer Build

| Action | Operation | Description |
| --- | --- | --- |
| [Build Criteria Offer](actions/build-offer-v2.md) | read | Builds a criteria offer in OpenSea. |

### Offer Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Fulfill Offer](actions/generate-offer-fulfillment-data-v2.md) | read | Retrieves offer fulfillment data from OpenSea. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | delete | Cancels an order in OpenSea. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from OpenSea. |

### Payment Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Token Details](actions/get-payment-token.md) | read | Retrieves a payment token from OpenSea. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search OpenSea](actions/search.md) | read | Finds items in OpenSea by search term. |

### Swap Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Swap Quote](actions/get-swap-quote.md) | read | Retrieves a swap quote from OpenSea. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Details Catalog](actions/get-token.md) | read | Retrieves a token from OpenSea. |
| [Get Top Tokens](actions/get-top-tokens.md) | read | Retrieves top tokens from OpenSea. |
| [Get Trending Tokens](actions/get-trending-tokens.md) | read | Retrieves trending tokens from OpenSea. |

### Token Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Balances By Wallet](actions/get-token-balances-by-account.md) | read | Retrieves token balances for an OpenSea account. |

### Trait

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Traits](actions/get-collection-traits.md) | read | Retrieves collection traits from OpenSea. |

