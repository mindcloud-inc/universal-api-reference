# <img src="https://images.mindcloud.co/apps/icons/rakuten-advertising-icon_1776797472400.png" alt="Rakuten Advertising logo" width="28" height="28"> Rakuten Advertising: Universal API

Get your API access token in Rakuten by opening Applications, clicking Generate Token, entering your numerical publisher SID in Token Scope (sid), and copying the generated bearer token here. Do not use APIs > Manage Tokens.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rakutenAdvertising/latest
- **Category:** Marketing / Advertising
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rakutenadvertising.com/
- **Vendor API docs:** https://developers.rakutenadvertising.com/documentation/en-US/affiliate_apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List advertisers](actions/list-advertisers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/list-advertisers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (35)

### Advanced Report Row

| Action | Operation | Description |
| --- | --- | --- |
| [Run advanced report](actions/run-advanced-report.md) | read | Retrieves an advanced report from Rakuten Advertising. |
| [Run advertiser advanced report](actions/run-advertiser-advanced-report.md) | read | Retrieves an advertiser advanced report from Rakuten Advertising. |
| [Run localized advanced report](actions/run-localized-advanced-report.md) | read | Retrieves a localized advanced report from Rakuten Advertising. |
| [Run network advanced report](actions/run-network-advanced-report.md) | read | Retrieves a network advanced report from Rakuten Advertising. |

### Advertiser

| Action | Operation | Description |
| --- | --- | --- |
| [Get advertiser](actions/get-advertiser.md) | read | Retrieves an advertiser from Rakuten Advertising. |
| [List advertisers](actions/list-advertisers.md) | read | Retrieves advertisers from Rakuten Advertising. |

### Advertiser Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search advertisers](actions/search-advertisers.md) | read | Finds advertisers in Rakuten Advertising by search criteria. |

### Banner Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get banner links](actions/get-banner-links.md) | read | Retrieves banner links from Rakuten Advertising. |

### Commissioning List

| Action | Operation | Description |
| --- | --- | --- |
| [Get commissioning list](actions/get-commissioning-list.md) | read | Retrieves a commissioning list from Rakuten Advertising. |
| [List commissioning lists](actions/list-commissioning-lists.md) | read | Retrieves commissioning lists from Rakuten Advertising. |

### Contributed Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [List contributed conversions](actions/list-contributed-conversions.md) | read | Retrieves contributed conversions from Rakuten Advertising. |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [List coupons](actions/list-coupons.md) | read | Retrieves coupons from Rakuten Advertising. |

### Coupon Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [List coupon metadata](actions/list-coupon-metadata.md) | read | Retrieves coupon metadata from Rakuten Advertising. |

### Creative Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get creative categories](actions/get-creative-categories.md) | read | Retrieves creative categories from Rakuten Advertising. |

### Deep Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create deep link](actions/create-deep-link.md) | create | Creates a deep link in Rakuten Advertising. |

### Drm Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get DRM links](actions/get-drm-links.md) | read | Retrieves DRM links from Rakuten Advertising. |

### Invoice Item Report Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get invoice item report](actions/get-invoice-item-report.md) | read | Retrieves an invoice item report from Rakuten Advertising. |

### Invoice Report Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get invoice report](actions/get-invoice-report.md) | read | Retrieves an invoice report from Rakuten Advertising. |

### Merchant

| Action | Operation | Description |
| --- | --- | --- |
| [Get merchant by ID](actions/get-merchant-by-id.md) | read | Retrieves a merchant from Rakuten Advertising by advertiser ID. |
| [Get merchants by application status](actions/get-merchants-by-application-status.md) | read | Retrieves merchants from Rakuten Advertising by application status. |
| [Get merchants by category](actions/get-merchants-by-category.md) | read | Retrieves merchants from Rakuten Advertising by category. |
| [Get merchants by name](actions/get-merchants-by-name.md) | read | Finds merchants in Rakuten Advertising by name. |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Get offer](actions/get-offer.md) | read | Retrieves an offer from Rakuten Advertising. |
| [List offers](actions/list-offers.md) | read | Retrieves offers from Rakuten Advertising. |

### Partnership

| Action | Operation | Description |
| --- | --- | --- |
| [Get partnership](actions/get-partnership.md) | read | Retrieves a partnership from Rakuten Advertising. |
| [List partnerships](actions/list-partnerships.md) | read | Retrieves partnerships from Rakuten Advertising. |

### Payment Report Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get payment report](actions/get-payment-report.md) | read | Retrieves a payment report from Rakuten Advertising. |

### Postback

| Action | Operation | Description |
| --- | --- | --- |
| [Create postback](actions/create-postback.md) | create | Creates a new postback in Rakuten Advertising. |
| [Delete postback](actions/delete-postback.md) | delete | Deletes an existing postback from Rakuten Advertising. |
| [Get postback](actions/get-postback.md) | read | Retrieves a postback from Rakuten Advertising. |
| [Update postback](actions/update-postback.md) | update | Updates an existing postback in Rakuten Advertising. |

### Product Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search products](actions/search-products.md) | read | Finds products in Rakuten Advertising by search criteria. |

### Signature Orders Payment Report Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get signature orders payment report](actions/get-signature-orders-payment-report.md) | read | Retrieves a signature orders payment report from Rakuten Advertising. |

### Text Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get text links](actions/get-text-links.md) | read | Retrieves text links from Rakuten Advertising. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List transactions](actions/list-transactions.md) | read | Retrieves transactions from Rakuten Advertising. |

