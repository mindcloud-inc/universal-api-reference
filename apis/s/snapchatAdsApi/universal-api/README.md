# Snapchat Ads: Universal API

Create, manage, and report on Snapchat advertising objects including organizations, ad accounts, campaigns, ad squads, ads, creatives, media, targeting, pixels, and performance stats through the Snapchat Marketing API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/snapchatAdsApi/latest
- **Category:** Marketing / Advertising
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://forbusiness.snapchat.com/advertising
- **Vendor API docs:** https://developers.snap.com/api/marketing-api/Ads-API/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatAdsApi/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Ad Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad Account](actions/get-ad-account.md) | read | Retrieves an ad account from Snapchat Ads. |
| [List Ad Accounts](actions/list-ad-accounts.md) | read | Retrieves ad accounts from Snapchat Ads. |
| [Update Ad Accounts](actions/update-ad-accounts.md) | update | Updates existing ad accounts in Snapchat Ads. |

### Ad Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaigns](actions/create-campaigns.md) | create | Creates new campaigns in Snapchat Ads. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Snapchat Ads. |
| [Fetch Campaigns by IDs](actions/fetch-campaigns-by-ids.md) | read | Retrieves campaigns from Snapchat Ads by campaign IDs. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Snapchat Ads. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Snapchat Ads. |
| [Update Campaigns](actions/update-campaigns.md) | update | Updates existing campaigns in Snapchat Ads. |

### Ad Squad

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ad Squads](actions/create-ad-squads.md) | create | Creates new ad squads in Snapchat Ads. |
| [Delete Ad Squad](actions/delete-ad-squad.md) | delete | Deletes an existing ad squad from Snapchat Ads. |
| [Fetch Ad Squads by IDs](actions/fetch-ad-squads-by-ids.md) | read | Retrieves ad squads from Snapchat Ads by ad squad IDs. |
| [Get Ad Squad](actions/get-ad-squad.md) | read | Retrieves an ad squad from Snapchat Ads. |
| [List Ad Squads by Ad Account](actions/list-ad-squads-by-ad-account.md) | read | Retrieves ad squads from Snapchat Ads by ad account. |
| [List Ad Squads by Campaign](actions/list-ad-squads-by-campaign.md) | read | Retrieves ad squads from Snapchat Ads by campaign. |
| [Update Ad Squads](actions/update-ad-squads.md) | update | Updates existing ad squads in Snapchat Ads. |

### Ads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ads](actions/create-ads.md) | create | Creates new ads in Snapchat Ads. |
| [Delete Ad](actions/delete-ad.md) | delete | Deletes an existing ad from Snapchat Ads. |
| [Fetch Ads by IDs](actions/fetch-ads-by-ids.md) | read | Retrieves ads from Snapchat Ads by ad IDs. |
| [Get Ad](actions/get-ad.md) | read | Retrieves an ad from Snapchat Ads. |
| [List Ads by Ad Account](actions/list-ads-by-ad-account.md) | read | Retrieves ads from Snapchat Ads by ad account. |
| [List Ads by Ad Squad](actions/list-ads-by-ad-squad.md) | read | Retrieves ads from Snapchat Ads by ad squad. |
| [List Ads by Campaign](actions/list-ads-by-campaign.md) | read | Retrieves ads from Snapchat Ads by campaign. |
| [Update Ads](actions/update-ads.md) | update | Updates existing ads in Snapchat Ads. |

### Billing Center

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Center](actions/get-billing-center.md) | read | Retrieves a billing center from Snapchat Ads. |
| [List Billing Centers](actions/list-billing-centers.md) | read | Retrieves billing centers from Snapchat Ads. |

### Creative Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Creatives](actions/create-creatives.md) | create | Creates new creatives in Snapchat Ads. |
| [Fetch Creatives by IDs](actions/fetch-creatives-by-ids.md) | read | Retrieves creatives from Snapchat Ads by creative IDs. |
| [Get Creative](actions/get-creative.md) | read | Retrieves a creative from Snapchat Ads. |
| [List Creatives](actions/list-creatives.md) | read | Retrieves creatives from Snapchat Ads. |

### Funding Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Funding Source](actions/get-funding-source.md) | read | Retrieves a funding source from Snapchat Ads. |
| [List Funding Sources](actions/list-funding-sources.md) | read | Retrieves funding sources from Snapchat Ads. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Create Media](actions/create-media.md) | create | Creates new media assets in Snapchat Ads. |
| [Fetch Media by IDs](actions/fetch-media-by-ids.md) | read | Retrieves media assets from Snapchat Ads by media IDs. |
| [Get Media](actions/get-media.md) | read | Retrieves a media asset from Snapchat Ads. |
| [List Media](actions/list-media.md) | read | Retrieves media assets from Snapchat Ads. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad Account Stats](actions/get-ad-account-stats.md) | read | Retrieves ad account performance stats from Snapchat Ads. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Snapchat Ads. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Snapchat Ads. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated Snapchat Ads user. |

