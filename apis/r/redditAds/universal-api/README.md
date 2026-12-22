# <img src="https://images.mindcloud.co/apps/icons/reddit-ads_1776112606855.png" alt="Reddit Ads logo" width="28" height="28"> Reddit Ads: Universal API

Manage Reddit campaigns, audiences, lead forms, pixels, and reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/redditAds/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ads.reddit.com/
- **Vendor API docs:** https://ads-api.reddit.com/docs/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Me](actions/get-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redditAds/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Ad

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ad](actions/create-ad.md) | create | Creates an ad in Reddit Ads. |
| [Get Ad](actions/get-ad.md) | read | Retrieves an ad from Reddit Ads. |
| [List Ads](actions/list-ads.md) | read | Retrieves ads for an ad account from Reddit Ads. |
| [Update Ad](actions/update-ad.md) | update | Updates an ad in Reddit Ads. |

### Ad Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad Account](actions/get-ad-account.md) | read | Retrieves an ad account from Reddit Ads. |
| [List Ad Accounts By Business](actions/list-ad-accounts-by-business.md) | read | Retrieves ad accounts for a business from Reddit Ads. |
| [Query Ad Accounts](actions/query-ad-accounts.md) | read | Finds ad accounts for a business in Reddit Ads. |

### Ad Account History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad Account History](actions/get-ad-account-history.md) | read | Retrieves the changelog for an ad account in Reddit Ads. |

### Ad Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ad Group](actions/create-ad-group.md) | create | Creates an ad group in Reddit Ads. |
| [Get Ad Group](actions/get-ad-group.md) | read | Retrieves an ad group from Reddit Ads. |
| [List Ad Groups](actions/list-ad-groups.md) | read | Retrieves ad groups for an ad account from Reddit Ads. |
| [Update Ad Group](actions/update-ad-group.md) | update | Updates an ad group in Reddit Ads. |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business](actions/get-business.md) | read | Retrieves a business from Reddit Ads. |
| [List My Businesses](actions/list-my-businesses.md) | read | Retrieves businesses for the authenticated user from Reddit Ads. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a campaign in Reddit Ads. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Reddit Ads. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns for an ad account from Reddit Ads. |
| [Update Campaign](actions/update-campaign.md) | update | Updates a campaign in Reddit Ads. |

### Community

| Action | Operation | Description |
| --- | --- | --- |
| [Search Communities](actions/search-communities.md) | read | Finds targetable communities in Reddit Ads by name or topic. |

### Conversion Event

| Action | Operation | Description |
| --- | --- | --- |
| [Post Conversion Events](actions/post-conversion-events.md) | create | Creates conversion events for a Reddit pixel. |

### Custom Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Audience](actions/create-custom-audience.md) | create | Creates a custom audience in Reddit Ads. |
| [Get Custom Audience](actions/get-custom-audience.md) | read | Retrieves a custom audience from Reddit Ads. |
| [List User Custom Audiences](actions/list-user-custom-audiences.md) | read | Retrieves custom audiences for an ad account from Reddit Ads. |
| [Update Custom Audience Users](actions/update-custom-audience-users.md) | update | Updates users in a custom audience in Reddit Ads. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Retrieves targetable devices from Reddit Ads. |

### Geolocation

| Action | Operation | Description |
| --- | --- | --- |
| [List Geolocations](actions/list-geolocations.md) | read | Retrieves targetable geolocations from Reddit Ads. |

### Interest

| Action | Operation | Description |
| --- | --- | --- |
| [List Interests](actions/list-interests.md) | read | Retrieves targetable interests from Reddit Ads. |

### Keyword Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [List Keyword Suggestions](actions/list-keyword-suggestions.md) | read | Retrieves keyword suggestions from input terms in Reddit Ads. |

### Lead Gen Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Gen Form](actions/create-lead-gen-form.md) | create | Creates a lead generation form in Reddit Ads. |
| [Get Lead Gen Form](actions/get-lead-gen-form.md) | read | Retrieves a lead generation form from Reddit Ads. |
| [List Lead Gen Forms](actions/list-lead-gen-forms.md) | read | Retrieves lead generation forms from Reddit Ads. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Me](actions/get-me.md) | read | Retrieves the authenticated user from Reddit Ads. |

### Pixel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Last Fired At](actions/get-last-fired-at.md) | read | Retrieves the last fired time for a Reddit pixel. |
| [List Pixels By Ad Account](actions/list-pixels-by-ad-account.md) | read | Retrieves pixels for an ad account from Reddit Ads. |
| [List Pixels By Business](actions/list-pixels-by-business.md) | read | Retrieves pixels for a business from Reddit Ads. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Report](actions/get-a-report.md) | read | Generates a metrics report in Reddit Ads. |

### Saved Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saved Audience](actions/create-saved-audience.md) | create | Creates a saved audience in Reddit Ads. |
| [Get Saved Audience](actions/get-saved-audience.md) | read | Retrieves a saved audience from Reddit Ads. |
| [List Saved Audiences](actions/list-saved-audiences.md) | read | Retrieves saved audiences from Reddit Ads. |
| [Update Saved Audience](actions/update-saved-audience.md) | update | Updates a saved audience in Reddit Ads. |

