# <img src="https://images.mindcloud.co/apps/icons/google-ads-icon_1782393619275.png" alt="Google Ads logo" width="28" height="28"> Google Ads: Universal API

Create campaigns, measure performance, and optimize Google ad spend.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleAds/latest
- **Category:** Marketing / Advertising
- **Actions:** 93
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ads.google.com/
- **Vendor API docs:** https://developers.google.com/google-ads/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accessible Customers](actions/list-accessible-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-accessible-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (93)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Budget Proposals](actions/list-account-budget-proposals.md) | read | Retrieves account budget proposals from Google Ads. |
| [List Account Budgets](actions/list-account-budgets.md) | read | Retrieves account budgets from Google Ads. |
| [List Billing Setups](actions/list-billing-setups.md) | read | Retrieves billing setups from Google Ads. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Add Campaign Criterion](actions/add-campaign-criterion.md) | create | Creates a campaign criterion in Google Ads. |
| [Add Keyword Criterion](actions/add-keyword-criterion.md) | create | Creates a keyword criterion in Google Ads. |
| [Add Negative Campaign Keyword](actions/add-negative-campaign-keyword.md) | create | Creates a negative campaign keyword in Google Ads. |
| [Attach Ad Group Ad Label](actions/attach-ad-group-ad-label.md) | create | Attaches a label to an ad group ad in Google Ads. |
| [Attach Ad Group Label](actions/attach-ad-group-label.md) | create | Attaches a label to an ad group in Google Ads. |
| [Attach Campaign Label](actions/attach-campaign-label.md) | create | Attaches a label to a campaign in Google Ads. |
| [Attach Keyword Label](actions/attach-keyword-label.md) | create | Attaches a label to a keyword criterion in Google Ads. |
| [Create Ad Group](actions/create-ad-group.md) | create | Creates an ad group in Google Ads. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a campaign in Google Ads. |
| [Create Campaign Budget](actions/create-campaign-budget.md) | create | Creates a campaign budget in Google Ads. |
| [Create Responsive Search Ad](actions/create-responsive-search-ad.md) | create | Creates a responsive search ad in Google Ads. |
| [Detach Ad Group Ad Label](actions/detach-ad-group-ad-label.md) | delete | Detaches a label from an ad group ad in Google Ads. |
| [Detach Ad Group Label](actions/detach-ad-group-label.md) | delete | Detaches a label from an ad group in Google Ads. |
| [Detach Campaign Label](actions/detach-campaign-label.md) | delete | Detaches a label from a campaign in Google Ads. |
| [Detach Keyword Label](actions/detach-keyword-label.md) | delete | Detaches a label from a keyword criterion in Google Ads. |
| [Enable Ad Group](actions/enable-ad-group.md) | update | Updates an ad group to enabled status in Google Ads. |
| [Enable Ad Group Ad](actions/enable-ad-group-ad.md) | update | Updates an ad group ad to enabled status in Google Ads. |
| [Enable Campaign](actions/enable-campaign.md) | update | Updates a campaign to enabled status in Google Ads. |
| [Enable Keyword Criterion](actions/enable-keyword-criterion.md) | update | Updates a keyword criterion to enabled status in Google Ads. |
| [Mutate Ad Group Assets](actions/mutate-ad-group-assets.md) | update | Creates, updates, or removes ad group assets in Google Ads. |
| [Mutate Asset Set Assets](actions/mutate-asset-set-assets.md) | update | Creates, updates, or removes asset set assets in Google Ads. |
| [Mutate Asset Sets](actions/mutate-asset-sets.md) | update | Creates, updates, or removes asset sets in Google Ads. |
| [Mutate Assets](actions/mutate-assets.md) | update | Creates, updates, or removes assets in Google Ads. |
| [Mutate Campaign Asset Sets](actions/mutate-campaign-asset-sets.md) | update | Creates, updates, or removes campaign asset sets in Google Ads. |
| [Mutate Campaign Assets](actions/mutate-campaign-assets.md) | update | Creates, updates, or removes campaign assets in Google Ads. |
| [Mutate Conversion Actions](actions/mutate-conversion-actions.md) | update | Creates, updates, or removes conversion actions in Google Ads. |
| [Mutate Conversion Custom Variables](actions/mutate-conversion-custom-variables.md) | update | Creates, updates, or removes conversion custom variables in Google Ads. |
| [Mutate Customer Assets](actions/mutate-customer-assets.md) | update | Creates, updates, or removes customer assets in Google Ads. |
| [Mutate Customer Conversion Goals](actions/mutate-customer-conversion-goals.md) | update | Creates, updates, or removes customer conversion goals in Google Ads. |
| [Pause Ad Group](actions/pause-ad-group.md) | update | Updates an ad group to paused status in Google Ads. |
| [Pause Ad Group Ad](actions/pause-ad-group-ad.md) | update | Updates an ad group ad to paused status in Google Ads. |
| [Pause Campaign](actions/pause-campaign.md) | update | Updates a campaign to paused status in Google Ads. |
| [Pause Keyword Criterion](actions/pause-keyword-criterion.md) | update | Updates a keyword criterion to paused status in Google Ads. |
| [Remove Ad Group](actions/remove-ad-group.md) | delete | Deletes an ad group from Google Ads. |
| [Remove Ad Group Ad](actions/remove-ad-group-ad.md) | delete | Deletes an ad group ad from Google Ads. |
| [Remove Campaign](actions/remove-campaign.md) | delete | Deletes a campaign from Google Ads. |
| [Remove Campaign Criterion](actions/remove-campaign-criterion.md) | delete | Deletes a campaign criterion from Google Ads. |
| [Remove Keyword Criterion](actions/remove-keyword-criterion.md) | delete | Deletes a keyword criterion from Google Ads. |
| [Update Ad Group](actions/update-ad-group.md) | update | Updates an existing ad group in Google Ads. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Google Ads. |
| [Update Campaign Budget](actions/update-campaign-budget.md) | update | Updates an existing campaign budget in Google Ads. |
| [Update Campaign Criterion](actions/update-campaign-criterion.md) | update | Updates an existing campaign criterion in Google Ads. |
| [Update Keyword Criterion](actions/update-keyword-criterion.md) | update | Updates an existing keyword criterion in Google Ads. |
| [Update Responsive Search Ad](actions/update-responsive-search-ad.md) | update | Updates an existing responsive search ad in Google Ads. |
| [Upload Call Conversions](actions/upload-call-conversions.md) | create | Uploads call conversions to Google Ads. |
| [Upload Click Conversions](actions/upload-click-conversions.md) | create | Uploads click conversions to Google Ads. |
| [Upload Conversion Adjustments](actions/upload-conversion-adjustments.md) | update | Uploads conversion adjustments to Google Ads. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Client](actions/create-customer-client.md) | create | Creates a customer client in Google Ads. |
| [Get Customer Overview](actions/get-customer-overview.md) | read |  |
| [List Accessible Customers](actions/list-accessible-customers.md) | read |  |
| [List Account Labels](actions/list-account-labels.md) | read | Retrieves account labels from Google Ads. |
| [List Customer Client Hierarchy](actions/list-customer-client-hierarchy.md) | read | Retrieves customer client hierarchy from Google Ads. |
| [List Customer Client Links](actions/list-customer-client-links.md) | read | Retrieves customer client links from Google Ads. |
| [List Customer Label Assignments](actions/list-customer-label-assignments.md) | read | Retrieves customer label assignments from Google Ads. |
| [List Customer Manager Links](actions/list-customer-manager-links.md) | read | Retrieves customer manager links from Google Ads. |
| [List Customer User Access](actions/list-customer-user-access.md) | read | Retrieves customer user access from Google Ads. |
| [List Customer User Access Invitations](actions/list-customer-user-access-invitations.md) | read | Retrieves customer user access invitations from Google Ads. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from your Google Ads account. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead Feedback](actions/add-lead-feedback.md) | create |  |
| [Get Local Services Lead](actions/get-local-services-lead.md) | read | Retrieves a local services lead from Google Ads. |
| [List Local Services Leads](actions/list-local-services-leads.md) | read | Retrieves local services leads from Google Ads. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Add Offline User Data Job Operations](actions/add-offline-user-data-job-operations.md) | update | Adds operations to an offline user data job in Google Ads. |
| [Create Offline User Data Job](actions/create-offline-user-data-job.md) | create | Creates an offline user data job in Google Ads. |
| [Get User List](actions/get-user-list.md) | read | Retrieves a user list from Google Ads. |
| [Mutate User Lists](actions/mutate-user-lists.md) | update | Creates, updates, or removes user lists in Google Ads. |
| [Run Offline User Data Job](actions/run-offline-user-data-job.md) | update | Runs an offline user data job in Google Ads. |

### Mutate

| Action | Operation | Description |
| --- | --- | --- |
| [Mutate Resources](actions/mutate-resources.md) | update | Creates, updates, or removes resources in Google Ads. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Ad Group Themes](actions/generate-ad-group-themes.md) | read | Generates ad group themes in Google Ads. |
| [Generate Keyword Forecast Metrics](actions/generate-keyword-forecast-metrics.md) | read | Generates keyword forecast metrics in Google Ads. |
| [Generate Keyword Historical Metrics](actions/generate-keyword-historical-metrics.md) | read | Generates keyword historical metrics in Google Ads. |
| [Generate Keyword Ideas](actions/generate-keyword-ideas.md) | read | Generates keyword ideas in Google Ads. |
| [Generate Recommendations](actions/generate-recommendations.md) | read | Generates recommendations for your Google Ads account. |
| [Get Ad Group Performance](actions/get-ad-group-performance.md) | read |  |
| [Get Ad Performance](actions/get-ad-performance.md) | read |  |
| [Get Asset Performance Report](actions/get-asset-performance-report.md) | read | Retrieves an asset performance report from Google Ads. |
| [Get Audience Segment Performance Report](actions/get-audience-segment-performance-report.md) | read | Retrieves an audience segment performance report from Google Ads. |
| [Get Budget Pacing Report](actions/get-budget-pacing-report.md) | read | Retrieves a budget pacing report from Google Ads. |
| [Get Campaign Daily Trend Report](actions/get-campaign-daily-trend-report.md) | read | Retrieves a campaign daily trend report from Google Ads. |
| [Get Conversion Action Performance Report](actions/get-conversion-action-performance-report.md) | read | Retrieves a conversion action performance report from Google Ads. |
| [Get Day and Hour Performance Report](actions/get-day-and-hour-performance-report.md) | read | Retrieves a day and hour performance report from Google Ads. |
| [Get Device Performance Report](actions/get-device-performance-report.md) | read | Retrieves a device performance report from Google Ads. |
| [Get Geo Performance Report](actions/get-geo-performance-report.md) | read | Retrieves a geo performance report from Google Ads. |
| [Get Keyword Performance](actions/get-keyword-performance.md) | read |  |
| [Get Landing Page Performance Report](actions/get-landing-page-performance-report.md) | read | Retrieves a landing page performance report from Google Ads. |
| [Get Recommendation](actions/get-recommendation.md) | read | Retrieves a recommendation from Google Ads. |
| [List Account Change Events](actions/list-account-change-events.md) | read | Retrieves account change events from Google Ads. |
| [List Account Change Status](actions/list-account-change-status.md) | read | Retrieves account change status from Google Ads. |
| [List Recommendations](actions/list-recommendations.md) | read | Retrieves recommendations from your Google Ads account. |
| [Search Google Ads](actions/search-google-ads.md) | read | Searches Google Ads using a custom GAQL query. |
| [Search Terms Report](actions/search-terms-report.md) | read | Retrieves a search terms report from Google Ads. |

