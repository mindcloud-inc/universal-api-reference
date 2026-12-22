# <img src="https://images.mindcloud.co/apps/icons/linked-in-icon_1777325342659.png" alt="LinkedIn Ads Reports logo" width="28" height="28"> LinkedIn Ads Reports: Universal API

Retrieve LinkedIn Ads reporting, campaign structure, and related marketing analytics data from LinkedIn Marketing APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkedInAdsReports/latest
- **Category:** Marketing / Advertising
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.linkedin.com
- **Vendor API docs:** https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads-reporting/ads-reporting?view=li-lms-2026-03

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Ad Analytics](actions/get-ad-analytics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-ad-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pivot": "ACCOUNT",
    "facet": "accounts=List(urn%3Ali%3AsponsoredAccount%3A123456)",
    "startYear": "2026",
    "startMonth": "4",
    "startDay": "1",
    "endYear": "2026",
    "endMonth": "4",
    "endDay": "26",
    "timeGranularity": "DAILY"
  }
}'
```

## Actions (19)

### Ad Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad Account](actions/get-ad-account.md) | read | Retrieves an ad account from LinkedIn Ads Reports. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from LinkedIn Ads Reports. |
| [Search Ad Accounts](actions/search-ad-accounts.md) | read | Finds ad accounts in LinkedIn Ads Reports. |
| [Search Campaigns](actions/search-campaigns.md) | read | Finds campaigns in LinkedIn Ads Reports. |

### Ad Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Group](actions/get-campaign-group.md) | read | Retrieves a campaign group from LinkedIn Ads Reports. |
| [Search Campaign Groups](actions/search-campaign-groups.md) | read | Finds campaign groups in LinkedIn Ads Reports. |

### Ads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Creative](actions/get-creative.md) | read | Retrieves a creative from LinkedIn Ads Reports. |
| [Search Creatives](actions/search-creatives.md) | read | Finds creatives in LinkedIn Ads Reports. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Analytics](actions/get-account-analytics.md) | read | Retrieves account analytics from LinkedIn Ads Reports. |
| [Get Ad Analytics](actions/get-ad-analytics.md) | read | Retrieves ad analytics from LinkedIn Ads Reports. |
| [Get Ad Statistics](actions/get-ad-statistics.md) | read | Retrieves ad statistics from LinkedIn Ads Reports. |
| [Get Campaign Analytics](actions/get-campaign-analytics.md) | read | Retrieves campaign analytics from LinkedIn Ads Reports. |
| [Get Company Demographics](actions/get-company-demographics.md) | read | Retrieves company demographics from LinkedIn Ads Reports. |
| [Get Country Demographics](actions/get-country-demographics.md) | read | Retrieves country demographics from LinkedIn Ads Reports. |
| [Get Creative Analytics](actions/get-creative-analytics.md) | read | Retrieves creative analytics from LinkedIn Ads Reports. |
| [Get Industry Demographics](actions/get-industry-demographics.md) | read | Retrieves industry demographics from LinkedIn Ads Reports. |
| [Get Job Function Demographics](actions/get-job-function-demographics.md) | read | Retrieves job function demographics from LinkedIn Ads Reports. |
| [Get Region Demographics](actions/get-region-demographics.md) | read | Retrieves region demographics from LinkedIn Ads Reports. |
| [Get Seniority Demographics](actions/get-seniority-demographics.md) | read | Retrieves seniority demographics from LinkedIn Ads Reports. |

