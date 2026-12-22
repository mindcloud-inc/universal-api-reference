# <img src="https://images.mindcloud.co/apps/icons/campaigncleaner-favicon_1774981203329.png" alt="Campaign Cleaner logo" width="28" height="28"> Campaign Cleaner: Universal API

Campaign Cleaner helps teams sanitize, optimize, analyze, and retrieve HTML email campaigns for better deliverability and client compatibility.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/campaignCleaner/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://campaigncleaner.com
- **Vendor API docs:** https://docs.campaigncleaner.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignCleaner/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes a campaign from Campaign Cleaner. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Campaign Cleaner. |
| [Get Campaign PDF Analysis](actions/get-campaign-pdf-analysis.md) | read | Retrieves a campaign PDF analysis from Campaign Cleaner. |
| [Get Campaign Status](actions/get-campaign-status.md) | read | Retrieves a campaign's status from Campaign Cleaner. |
| [Get Credits](actions/get-credits.md) | read | Retrieves remaining credits from Campaign Cleaner. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Campaign Cleaner. |
| [Send Campaign](actions/send-campaign.md) | create | Submits a campaign for processing in Campaign Cleaner. |

