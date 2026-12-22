# <img src="https://images.mindcloud.co/apps/icons/favicon-www-ayrshare-com-48x48_1777038560356.png" alt="Ayrshare logo" width="28" height="28"> Ayrshare: Universal API

Unified social media API for publishing posts, managing post history, validating content, generating AI social copy, managing media, profiles, RSS feeds, webhooks, and retrieving social analytics across Ayrshare-supported networks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ayrshare/latest
- **Category:** Marketing / Social Media
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ayrshare.com
- **Vendor API docs:** https://www.ayrshare.com/docs/apis/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile Details](actions/get-user-profile-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/get-user-profile-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Profile JWT](actions/generate-profile-jwt.md) | create | Generates a single sign-on JWT in Ayrshare. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Add RSS Feed](actions/add-rss-feed.md) | create | Creates a new RSS feed in Ayrshare. |
| [Check Post Length](actions/check-post-length.md) | read | Checks post length against platform limits in Ayrshare. |
| [Delete Post](actions/delete-post.md) | delete | Deletes a post from Ayrshare. |
| [Delete RSS Feed](actions/delete-rss-feed.md) | delete | Deletes an RSS feed from Ayrshare. |
| [Get Post](actions/get-post.md) | read | Retrieves a post by Ayrshare post ID. |
| [Get Post History By ID](actions/get-post-history-by-id.md) | read | Retrieves post history by ID from Ayrshare. |
| [List Platform Post History](actions/list-platform-post-history.md) | read | Retrieves post history for a platform from Ayrshare. |
| [List Post History](actions/list-post-history.md) | read | Retrieves post history from Ayrshare. |
| [List RSS Feeds](actions/list-rss-feeds.md) | read | Retrieves RSS feeds from Ayrshare. |
| [Moderate Content](actions/moderate-content.md) | read | Checks text for harmful or inappropriate content in Ayrshare. |
| [Publish Post](actions/publish-post.md) | create | Publishes a post to social networks with Ayrshare. |
| [Update RSS Feed](actions/update-rss-feed.md) | update | Updates an existing RSS feed in Ayrshare. |
| [Update Scheduled Post](actions/update-scheduled-post.md) | update | Updates a scheduled post in Ayrshare. |
| [Validate Post](actions/validate-post.md) | read | Validates a post before publishing in Ayrshare. |

### Creative Assets

| Action | Operation | Description |
| --- | --- | --- |
| [List Media Gallery](actions/list-media-gallery.md) | read | Retrieves media from the Ayrshare gallery. |
| [Verify Media URL](actions/verify-media-url.md) | read | Verifies a media URL in Ayrshare. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Post Sentiment](actions/analyze-post-sentiment.md) | read | Analyzes sentiment for a post or comment in Ayrshare. |
| [Generate Post Text](actions/generate-post-text.md) | create | Generates a social post with AI in Ayrshare. |
| [Rewrite Post](actions/rewrite-post.md) | create | Generates post rewrites with AI in Ayrshare. |
| [Translate Post](actions/translate-post.md) | create | Translates a post in Ayrshare. |

### Landing Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Short Link](actions/create-short-link.md) | create | Creates a short link in Ayrshare. |
| [Update Short Link](actions/update-short-link.md) | update | Updates a short link in Ayrshare. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Analytics](actions/get-link-analytics.md) | read | Retrieves short link analytics from Ayrshare. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Check Banned Hashtag](actions/check-banned-hashtag.md) | read | Checks whether a hashtag is banned in Ayrshare. |
| [Generate Auto Hashtags](actions/generate-auto-hashtags.md) | create | Adds relevant hashtags to a post in Ayrshare. |
| [Recommend Hashtags](actions/recommend-hashtags.md) | read | Finds hashtag suggestions by keyword in Ayrshare. |
| [Search Hashtags](actions/search-hashtags.md) | read | Searches hashtag posts in Ayrshare. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Profile](actions/create-user-profile.md) | create | Creates a new user profile in Ayrshare. |
| [List User Profiles](actions/list-user-profiles.md) | read | Retrieves user profiles from Ayrshare. |
| [Update User Profile](actions/update-user-profile.md) | update | Updates an existing user profile in Ayrshare. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile Details](actions/get-user-profile-details.md) | read | Retrieves user profile details from Ayrshare. |

