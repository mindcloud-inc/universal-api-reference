# <img src="https://images.mindcloud.co/apps/icons/adyntel_1783966062060.png" alt="Adyntel logo" width="28" height="28"> Adyntel: Universal API

Adyntel provides ad intelligence endpoints for Facebook, Google, LinkedIn, TikTok, Google Shopping, and domain keyword analysis.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/adyntelAPI/latest
- **Category:** Marketing / Advertising
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.adyntel.com
- **Vendor API docs:** https://docs.adyntel.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Meta Ads by Keyword](actions/search-meta-ads-by-keyword.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/search-meta-ads-by-keyword/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "shopify"
  }
}'
```

## Actions (10)

### Ads

| Action | Operation | Description |
| --- | --- | --- |
| [Get TikTok Ad Details](actions/get-tik-tok-ad-details.md) | read | Retrieves TikTok ad details from Adyntel by ad ID. |
| [List Facebook and Instagram Ads](actions/list-facebook-and-instagram-ads.md) | read | Retrieves Facebook and Instagram ads from Adyntel by company or page. |
| [List Google Ads](actions/list-google-ads.md) | read | Retrieves Google ads from Adyntel by company domain. |
| [List LinkedIn Ads](actions/list-linked-in-ads.md) | read | Retrieves LinkedIn ads from Adyntel by company domain. |
| [Search LinkedIn Ads by Keyword](actions/search-linked-in-ads-by-keyword.md) | read | Finds LinkedIn ads in Adyntel by keyword. |
| [Search Meta Ads by Keyword](actions/search-meta-ads-by-keyword.md) | read | Finds Meta ads in Adyntel by keyword. |
| [Search TikTok Ads](actions/search-tik-tok-ads.md) | read | Finds TikTok ads in Adyntel by keyword. |

### Domain Keywords

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Keywords](actions/get-domain-keywords.md) | read | Retrieves paid and organic keywords for a domain in Adyntel. |

### Shopping Ads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google Shopping Status](actions/get-google-shopping-status.md) | read | Retrieves Google Shopping search results from Adyntel by search ID. |
| [List Google Shopping Ads](actions/list-google-shopping-ads.md) | read | Starts a Google Shopping ad search in Adyntel by company domain. |

