# <img src="https://images.mindcloud.co/apps/icons/piloterr-icon_1775072024314.png" alt="Piloterr logo" width="28" height="28"> Piloterr: Universal API

Piloterr provides API endpoints for search, company intelligence, website analysis, marketplace data extraction, and profile enrichment across public web sources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piloterr/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piloterr.com
- **Vendor API docs:** https://docs.piloterr.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crunchbase Company Info](actions/get-crunchbase-company-info.md) | read |  |
| [Get LinkedIn Company Info](actions/get-linkedin-company-info.md) | read |  |
| [Get Owler Company Info](actions/get-owler-company-info.md) | read |  |
| [Get Trustpilot Company Info](actions/get-trustpilot-company-info.md) | read |  |
| [Search Crunchbase](actions/search-crunchbase.md) | read |  |
| [Search Owler Companies](actions/search-owler-companies.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Job Info](actions/get-linkedin-job-info.md) | read |  |
| [Search Google Jobs](actions/search-google-jobs.md) | read |  |
| [Search LinkedIn Jobs](actions/search-linkedin-jobs.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Product Info](actions/get-linkedin-product-info.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Email Domain](actions/analyze-email-domain.md) | read |  |
| [Check Domain DNSBL](actions/check-domain-dnsbl.md) | read |  |
| [Check Domain Malicious](actions/check-domain-malicious.md) | read |  |
| [Count LinkedIn Jobs](actions/count-linkedin-jobs.md) | read |  |
| [Detect Website Technologies](actions/detect-website-technologies.md) | read |  |
| [Find Professional Email](actions/find-professional-email.md) | read |  |
| [Get Crunchbase Funding Round](actions/get-crunchbase-funding-round.md) | read |  |
| [Get Google Search Autocomplete](actions/get-google-search-autocomplete.md) | read |  |
| [Get LinkedIn Post Info](actions/get-linkedin-post-info.md) | read |  |
| [Get Similarweb Domain](actions/get-similarweb-domain.md) | read |  |
| [Get Usage](actions/get-usage.md) | read |  |
| [List Crunchbase Funding Rounds](actions/list-crunchbase-funding-rounds.md) | read |  |
| [Lookup Domain Whois](actions/lookup-domain-whois.md) | read |  |
| [Search Bing](actions/search-bing.md) | read |  |
| [Search Brave](actions/search-brave.md) | read |  |
| [Search Google](actions/search-google.md) | read |  |
| [Search Google Images](actions/search-google-images.md) | read |  |
| [Search Google News](actions/search-google-news.md) | read |  |
| [Search Google Videos](actions/search-google-videos.md) | read |  |
| [Search Similarweb](actions/search-similarweb.md) | read |  |
| [Verify Email Address](actions/verify-email-address.md) | read |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crunchbase People Info](actions/get-crunchbase-people-info.md) | read |  |
| [Get LinkedIn Profile Info](actions/get-linkedin-profile-info.md) | read |  |

