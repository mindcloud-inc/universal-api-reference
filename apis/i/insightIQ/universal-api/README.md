# <img src="https://images.mindcloud.co/apps/icons/insight-iq_1776089753480.png" alt="InsightIQ logo" width="28" height="28"> InsightIQ: Universal API

Creator intelligence API for work-platform connections, creator discovery, public-content analytics, safety screening, trends, and webhook-driven data workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/insightIQ/latest
- **Category:** Marketing
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://insightiq.ai
- **Vendor API docs:** https://docs.insightiq.ai/docs/api-reference/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Work Platforms](actions/list-work-platforms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/list-work-platforms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (38)

### Connection Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connection Link](actions/create-connection-link.md) | create | Creates a new connection link in InsightIQ. |

### Content Comments Fetch Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Async Content Comments Fetch](actions/create-async-content-comments-fetch.md) | create | Creates an async content comments fetch request in InsightIQ. |

### Content Comments Fetch Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Content Comments Fetch](actions/get-async-content-comments-fetch.md) | read | Retrieves an async content comments result from InsightIQ. |

### Creator Brand

| Action | Operation | Description |
| --- | --- | --- |
| [List Creator Brands](actions/list-creator-brands.md) | read | Retrieves available creator brands from InsightIQ. |

### Creator Contact Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Creator Contact Info](actions/get-creator-contact-info.md) | read | Retrieves creator contact information from InsightIQ. |

### Creator Content

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Public Creator Content](actions/fetch-public-creator-content.md) | read | Retrieves public creator content from InsightIQ. |

### Creator Interest

| Action | Operation | Description |
| --- | --- | --- |
| [List Creator Interests](actions/list-creator-interests.md) | read | Retrieves available creator interests from InsightIQ. |

### Creator Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Creator Languages](actions/list-creator-languages.md) | read | Retrieves available creator languages from InsightIQ. |

### Creator Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Creator Locations](actions/list-creator-locations.md) | read | Finds creator locations in InsightIQ by substring. |

### Creator Profile Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Creator Profile Analytics](actions/get-creator-profile-analytics.md) | read | Retrieves creator profile analytics from InsightIQ. |

### Creator Profile Analytics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Creator Profile Analytics](actions/get-async-creator-profile-analytics.md) | read | Retrieves an async creator analytics result from InsightIQ. |

### Creator Profile Analytics Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Async Creator Profile Analytics](actions/create-async-creator-profile-analytics.md) | create | Creates an async creator analytics request in InsightIQ. |

### Creator Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Search Creator Topics](actions/search-creator-topics.md) | read | Finds creator topics in InsightIQ by keyword. |

### Creator Topic Relevance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Creator Topic Relevance](actions/get-creator-topic-relevance.md) | read | Retrieves creator topic relevance from InsightIQ. |

### Education Degree

| Action | Operation | Description |
| --- | --- | --- |
| [List Professional Education Degrees](actions/list-professional-education-degrees.md) | read | Finds education degrees in InsightIQ by substring. |

### Education Institute

| Action | Operation | Description |
| --- | --- | --- |
| [List Professional Education Institutes](actions/list-professional-education-institutes.md) | read | Finds education institutes in InsightIQ by substring. |

### Flagging Criteria

| Action | Operation | Description |
| --- | --- | --- |
| [List Flagging Criteria](actions/list-flagging-criteria.md) | read | Retrieves available flagging criteria from InsightIQ. |

### Media Safety Screening

| Action | Operation | Description |
| --- | --- | --- |
| [Create Media Safety Screening](actions/create-media-safety-screening.md) | create | Creates a media safety screening in InsightIQ. |
| [Get Media Safety Screening](actions/get-media-safety-screening.md) | read | Retrieves a media safety screening from InsightIQ. |

### Professional Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Professional Companies](actions/list-professional-companies.md) | read | Finds professional companies in InsightIQ by substring. |

### Professional Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Professional Locations](actions/list-professional-locations.md) | read | Finds professional locations in InsightIQ by substring. |

### Professional Topic

| Action | Operation | Description |
| --- | --- | --- |
| [List Professional Topics](actions/list-professional-topics.md) | read | Finds professional topics in InsightIQ by keyword. |

### Sdk Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create SDK Token](actions/create-sdk-token.md) | create | Creates a new SDK token in InsightIQ. |

### Talks About Topic

| Action | Operation | Description |
| --- | --- | --- |
| [List Professional Talks About](actions/list-professional-talks-about.md) | read | Finds talks-about topics in InsightIQ by substring. |

### Trending Creator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trending Creators](actions/get-trending-creators.md) | read | Retrieves current trending creators from InsightIQ. |

### Trending Hashtag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trending Hashtags](actions/get-trending-hashtags.md) | read | Retrieves current trending hashtags from InsightIQ. |

### Trending Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trending Videos](actions/get-trending-videos.md) | read | Retrieves current trending videos from InsightIQ. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in InsightIQ. |
| [Get User](actions/get-user.md) | read | Retrieves a single user from InsightIQ. |
| [Get User By External ID](actions/get-user-by-external-id.md) | read | Finds a user in InsightIQ by external ID. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from InsightIQ. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in InsightIQ. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from InsightIQ. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a single webhook from InsightIQ. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from InsightIQ. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in InsightIQ. |

### Work Platform

| Action | Operation | Description |
| --- | --- | --- |
| [Get Work Platform](actions/get-work-platform.md) | read | Retrieves a work platform from InsightIQ. |
| [List Work Platforms](actions/list-work-platforms.md) | read | Retrieves available work platforms from InsightIQ. |

