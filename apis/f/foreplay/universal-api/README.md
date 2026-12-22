# <img src="https://images.mindcloud.co/apps/icons/foreplay_1774987982258.png" alt="Foreplay logo" width="28" height="28"> Foreplay: Universal API

Search, filter, and analyze Foreplay ads, brands, boards, swipefile, and usage data through the Foreplay Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/foreplay/latest
- **Category:** Marketing / Advertising
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.foreplay.co
- **Vendor API docs:** https://docs.foreplay.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Ad

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad](actions/get-ad.md) | read | Retrieves a Foreplay ad by public ad ID. |
| [Get Ad by ID](actions/get-ad-by-id.md) | read | Retrieves a Foreplay ad by internal ID. |
| [List Ad Duplicates](actions/list-ad-duplicates.md) | read | Retrieves ads in Foreplay sharing an ad's creative. |
| [List Board Ads](actions/list-board-ads.md) | read | Retrieves ads from a specific Foreplay board. |
| [List Brand Ads by Brand ID](actions/list-brand-ads-by-brand-id.md) | read | Retrieves ads for one or more Foreplay brand IDs. |
| [List Brand Ads by Page ID](actions/list-brand-ads-by-page-id.md) | read | Retrieves ads for a Facebook page ID in Foreplay. |
| [List Spyder Brand Ads](actions/list-spyder-brand-ads.md) | read | Retrieves ads for a tracked Spyder brand in Foreplay. |
| [List Swipefile Ads](actions/list-swipefile-ads.md) | read | Retrieves your saved swipefile ads from Foreplay. |
| [Search Discovery Ads](actions/search-discovery-ads.md) | read | Finds ads in Foreplay's discovery index. |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [List Boards](actions/list-boards.md) | read | Retrieves your accessible boards from Foreplay. |

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Brands by Ads](actions/discover-brands-by-ads.md) | read | Finds brands in Foreplay by ad characteristics. |
| [Get Spyder Brand](actions/get-spyder-brand.md) | read | Retrieves a tracked Spyder brand from Foreplay. |
| [List Board Brands](actions/list-board-brands.md) | read | Retrieves brands from a specific Foreplay board. |
| [List Brands by Domain](actions/list-brands-by-domain.md) | read | Finds Foreplay brands by advertising domain. |
| [List Spyder Brands](actions/list-spyder-brands.md) | read | Retrieves your tracked Spyder brands from Foreplay. |
| [Search Discovery Brands](actions/search-discovery-brands.md) | read | Finds brands in Foreplay's discovery index. |

### Brand Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brand Analytics](actions/get-brand-analytics.md) | read | Retrieves brand analytics data from Foreplay. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves your Foreplay account usage details. |

