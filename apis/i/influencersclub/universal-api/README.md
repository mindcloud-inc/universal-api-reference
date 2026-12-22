# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-04-01-at-16_1775073118297.png" alt="Influencers.club logo" width="28" height="28"> Influencers.club: Universal API

Discover creators and enrich social profiles with creator data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/influencersclub/latest
- **Category:** Marketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://influencers.club
- **Vendor API docs:** https://docs.influencers.club

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account Credits And Usage](actions/retrieve-account-credits-and-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/retrieve-account-credits-and-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Accountcredits

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Account Credits And Usage](actions/retrieve-account-credits-and-usage.md) | read | Retrieves account credits and usage details from Influencers.club. |

### Audiencebrandcategories

| Action | Operation | Description |
| --- | --- | --- |
| [List Audience Brand Categories](actions/list-audience-brand-categories.md) | read | Retrieves audience brand categories from Influencers.club. |

### Audiencebrandnames

| Action | Operation | Description |
| --- | --- | --- |
| [List Audience Brand Names](actions/list-audience-brand-names.md) | read | Retrieves audience brand names from Influencers.club. |

### Audienceinterests

| Action | Operation | Description |
| --- | --- | --- |
| [List Audience Interests](actions/list-audience-interests.md) | read | Retrieves audience interests from Influencers.club. |

### Audiencelocations

| Action | Operation | Description |
| --- | --- | --- |
| [List Audience Locations](actions/list-audience-locations.md) | read | Retrieves audience locations from Influencers.club. |

### Audienceoverlap

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Creator Audience Overlap](actions/compare-creator-audience-overlap.md) | read | Retrieves audience overlap metrics for multiple creators in Influencers.club. |

### Connectedsocials

| Action | Operation | Description |
| --- | --- | --- |
| [Find Creator Connected Socials](actions/find-creator-connected-socials.md) | read | Finds verified connected social accounts for a creator in Influencers.club. |

### Creatorpostdetails

| Action | Operation | Description |
| --- | --- | --- |
| [Get Creator Content Details](actions/get-creator-content-details.md) | read | Retrieves detailed metrics for specific creator content in Influencers.club. |

### Creatorposts

| Action | Operation | Description |
| --- | --- | --- |
| [List Creator Content Posts](actions/list-creator-content-posts.md) | read | Retrieves recent creator posts from Influencers.club by platform and handle. |

### Creatorsearch

| Action | Operation | Description |
| --- | --- | --- |
| [Search Creators (Discovery)](actions/search-creators-discovery.md) | read | Finds creators in Influencers.club by platform-specific discovery filters. |

### Discoverybrands

| Action | Operation | Description |
| --- | --- | --- |
| [List Discovery Brands](actions/list-discovery-brands.md) | read | Retrieves discovery brand filters from Influencers.club. |

### Discoverygames

| Action | Operation | Description |
| --- | --- | --- |
| [List Discovery Games](actions/list-discovery-games.md) | read | Retrieves Twitch game filters from Influencers.club. |

### Discoverylanguages

| Action | Operation | Description |
| --- | --- | --- |
| [List Discovery Languages](actions/list-discovery-languages.md) | read | Retrieves supported discovery languages from Influencers.club. |

### Discoverylocations

| Action | Operation | Description |
| --- | --- | --- |
| [List Discovery Locations By Platform](actions/list-discovery-locations-by-platform.md) | read | Retrieves discovery locations for a platform from Influencers.club. |

### Discoveryyoutubetopics

| Action | Operation | Description |
| --- | --- | --- |
| [List Discovery YouTube Topics](actions/list-discovery-youtube-topics.md) | read | Retrieves YouTube discovery topics from Influencers.club. |

### Enrichedcreatoremail

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Creator By Email](actions/enrich-creator-by-email.md) | read | Retrieves creator enrichment data from Influencers.club by email address. |

### Enrichedcreatorfull

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Creator By Handle (Full)](actions/enrich-creator-by-handle-full.md) | read | Retrieves full creator enrichment data from Influencers.club by handle. |

### Enrichedcreatorraw

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Creator By Handle (Raw)](actions/enrich-creator-by-handle-raw.md) | read | Retrieves raw creator profile data from Influencers.club by handle. |

### Enrichmentbatch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Enrichment Batch](actions/create-enrichment-batch.md) | create | Creates a batch enrichment job in Influencers.club from a CSV. |

### Enrichmentbatchresult

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Enrichment Batch Results](actions/retrieve-enrichment-batch-results.md) | read | Retrieves batch enrichment results from Influencers.club. |

### Enrichmentbatchresume

| Action | Operation | Description |
| --- | --- | --- |
| [Resume Enrichment Batch](actions/resume-enrichment-batch.md) | update | Resumes a paused batch enrichment job in Influencers.club. |

### Enrichmentbatchstatus

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Enrichment Batch Status](actions/retrieve-enrichment-batch-status.md) | read | Retrieves batch enrichment job status from Influencers.club. |

### Similarcreators

| Action | Operation | Description |
| --- | --- | --- |
| [Find Similar Creators](actions/find-similar-creators.md) | read | Finds creators similar to a reference creator in Influencers.club. |

