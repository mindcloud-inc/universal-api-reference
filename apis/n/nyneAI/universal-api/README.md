# <img src="https://images.mindcloud.co/apps/icons/nyne-ai_1776859837917.png" alt="Nyne AI logo" width="28" height="28"> Nyne AI: Universal API

Nyne AI provides APIs for person enrichment, people search, social intelligence, company enrichment, company discovery, funding, and seller/feature checks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nyneAI/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nyne.ai/
- **Vendor API docs:** https://api.nyne.ai/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Usage](actions/get-api-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/get-api-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Search Person Articles](actions/search-person-articles.md) | read | Retrieves articles about a person from Nyne AI. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Companies From Web](actions/discover-companies-from-web.md) | read | Finds companies from web research in Nyne AI. |
| [Enrich Company](actions/enrich-company.md) | read | Retrieves enriched details for a company from Nyne AI. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Nyne AI by industry or keyword. |

### Company Need

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Company Needs](actions/analyze-company-needs.md) | read | Retrieves company pain points from Nyne AI. |

### Competitor Engagement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Competitor Engagements](actions/get-competitor-engagements.md) | read | Retrieves competitor engagements for people from Nyne AI. |

### Feature Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Company Feature](actions/check-company-feature.md) | read | Retrieves feature detection details for a company from Nyne AI. |

### Funding

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Funding](actions/get-company-funding.md) | read | Retrieves company funding details from Nyne AI. |

### Investor

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Investor](actions/lookup-investor.md) | read | Retrieves investor fund profiles from Nyne AI. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Find Person Leads](actions/find-person-leads.md) | read | Finds person leads in Nyne AI. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Discover People By Keywords](actions/discover-people-by-keywords.md) | read | Finds people in Nyne AI by keywords. |
| [Discover People From Web](actions/discover-people-from-web.md) | read | Finds people from web research in Nyne AI. |
| [Enrich Person](actions/enrich-person.md) | read | Retrieves enriched details for a person from Nyne AI. |
| [Find Event Attendees](actions/find-event-attendees.md) | read | Finds people attending an event in Nyne AI. |
| [Search People](actions/search-people.md) | read | Finds people in Nyne AI by natural-language query. |

### Person Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Ask About Person](actions/ask-about-person.md) | read | Retrieves answers about a person from Nyne AI. |

### Person Research

| Action | Operation | Description |
| --- | --- | --- |
| [Deep Research Person](actions/deep-research-person.md) | read | Retrieves deep research about a person from Nyne AI. |

### Person Simulation

| Action | Operation | Description |
| --- | --- | --- |
| [Simulate Person Response](actions/simulate-person-response.md) | read | Retrieves a simulated response from a person in Nyne AI. |

### Personal Interest

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Personal Interests](actions/discover-personal-interests.md) | read | Retrieves personal interests for a person from Nyne AI. |

### Seller Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Company Seller Fit](actions/check-company-seller-fit.md) | read | Retrieves seller fit details for a company from Nyne AI. |

### Social Interaction

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Social Interactions](actions/fetch-social-interactions.md) | read | Retrieves social interactions for a person from Nyne AI. |

### Social Post

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Person Newsfeed](actions/fetch-person-newsfeed.md) | read | Retrieves social media posts for a person from Nyne AI. |

### Social Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Find Single Social Profile](actions/find-single-social-profile.md) | read | Retrieves one social profile for a person from Nyne AI. |
| [Find Social Profiles](actions/find-social-profiles.md) | read | Retrieves social profiles for a person from Nyne AI. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Usage](actions/get-api-usage.md) | read | Retrieves API usage details from Nyne AI. |

