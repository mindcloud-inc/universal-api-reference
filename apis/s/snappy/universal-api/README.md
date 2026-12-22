# <img src="https://images.mindcloud.co/apps/icons/id3j1cckov-1775757159638_1775757164148.jpeg" alt="Snappy logo" width="28" height="28"> Snappy: Universal API

Snappy is a corporate gifting platform for sending gift collections, swag, and experiences to employees, customers, and prospects.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/snappy/latest
- **Category:** Commerce
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.snappy.com
- **Vendor API docs:** https://docs.snappy.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Keys](actions/get-api-keys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snappy/actions/get-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in Snappy. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Snappy. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Snappy. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Order Address](actions/autocomplete-order-address.md) | read | Finds shipping address suggestions in Snappy by partial input. |
| [Validate Order Address](actions/validate-order-address.md) | read | Validates a shipping address in Snappy. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in Snappy. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an existing API key from Snappy. |
| [Get API Keys](actions/get-api-keys.md) | read | Retrieves API keys from Snappy. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Snappy. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Snappy. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Snappy. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Snappy. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from Snappy. |

### Collection Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Product](actions/get-collection-product.md) | read | Retrieves a product from a specific Snappy collection. |
| [List Collection Products](actions/list-collection-products.md) | read | Retrieves products from a specific Snappy collection. |

### Demo Gift

| Action | Operation | Description |
| --- | --- | --- |
| [Create Demo Gift](actions/create-demo-gift.md) | create | Creates a non-claimable demo gift in Snappy. |

### Estimated Cost

| Action | Operation | Description |
| --- | --- | --- |
| [Get Estimated Cost](actions/get-estimated-cost.md) | read | Retrieves a campaign cost estimate from Snappy. |

### Gift

| Action | Operation | Description |
| --- | --- | --- |
| [Claim Gift](actions/claim-gift.md) | update | Claims an existing gift in Snappy. |
| [Create Gifts](actions/create-gifts.md) | create | Creates one or more gifts in Snappy. |
| [Expire Gift](actions/expire-gift.md) | update | Expires an existing unclaimed gift in Snappy. |
| [Get Gift](actions/get-gift.md) | read | Retrieves a gift from Snappy. |
| [List Gifts](actions/list-gifts.md) | read | Retrieves gifts from Snappy. |
| [Update Gift](actions/update-gift.md) | update | Updates an existing unclaimed gift in Snappy. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from Snappy. |

### Product Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Tags](actions/list-product-tags.md) | read | Retrieves product tags from Snappy. |

### Product Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Variant](actions/get-variant.md) | read | Retrieves a variant from Snappy. |
| [List Product Variants](actions/list-product-variants.md) | read | Retrieves variants for a product from Snappy. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create | Creates a new recipient in Snappy. |
| [Delete Recipient](actions/delete-recipient.md) | delete | Deletes an existing recipient from Snappy. |
| [Get Recipient](actions/get-recipient.md) | read | Retrieves a recipient from Snappy. |
| [List Recipients](actions/list-recipients.md) | read | Retrieves recipients from Snappy. |
| [Update Recipient](actions/update-recipient.md) | update | Updates an existing recipient in Snappy. |

