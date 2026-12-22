# <img src="https://images.mindcloud.co/apps/icons/ritekit_1775769043538.png" alt="Ritekit logo" width="28" height="28"> Ritekit: Universal API

Generate hashtags, emoji suggestions, social-media previews, company logos, and related social publishing assets through the official RiteKit API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ritekit/latest
- **Category:** Marketing / Social Media
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ritekit.com/
- **Vendor API docs:** https://documenter.getpostman.com/view/2010712/SzS7Qku5?version=latest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Trending Hashtags](actions/list-trending-hashtags.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/list-trending-hashtags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Article From URL](actions/extract-article-from-url.md) | read | Extracts article text from a URL with Ritekit. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Brand Colors](actions/get-company-brand-colors.md) | read | Retrieves company brand colors from Ritekit. |
| [Get Company Logo](actions/get-company-logo.md) | read | Retrieves a company logo from Ritekit. |
| [Get Domains From Company Name](actions/get-domains-from-company-name.md) | read | Retrieves likely domains for a company name. |

### Email Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Disposable Email](actions/detect-disposable-email.md) | read | Detects whether an email address is disposable. |
| [Detect Freemail Address](actions/detect-freemail-address.md) | read | Detects whether an email uses a freemail provider. |
| [Extract Name From Email](actions/extract-name-from-email.md) | read | Extracts a likely name from an email address. |
| [Get Full Email Insights](actions/get-full-email-insights.md) | read | Retrieves full email insights from Ritekit. |
| [Suggest Email Typo Fixes](actions/suggest-email-typo-fixes.md) | read | Retrieves likely typo fixes for an email domain. |

### Emoji

| Action | Operation | Description |
| --- | --- | --- |
| [Get Emoji Suggestions](actions/get-emoji-suggestions.md) | read | Retrieves emoji suggestions from Ritekit for text. |

### Hashtag

| Action | Operation | Description |
| --- | --- | --- |
| [Clean Banned Instagram Hashtags](actions/clean-banned-instagram-hashtags.md) | read | Removes banned Instagram hashtags with Ritekit. |
| [Get Hashtag Stats](actions/get-hashtag-stats.md) | read | Retrieves real-time stats for Ritekit hashtags. |
| [Get Hashtag Suggestions For Image](actions/get-hashtag-suggestions-for-image.md) | read | Retrieves Ritekit hashtag suggestions for an image. |
| [Get Hashtag Suggestions For Text](actions/get-hashtag-suggestions-for-text.md) | read | Retrieves Ritekit hashtag suggestions for text. |
| [Get Hashtag Suggestions For URL](actions/get-hashtag-suggestions-for-url.md) | read | Retrieves Ritekit hashtag suggestions for a URL. |
| [List Trending Hashtags](actions/list-trending-hashtags.md) | read | Retrieves trending hashtags from Ritekit. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Top Image From URL](actions/extract-top-image-from-url.md) | read | Retrieves the top image from a URL with Ritekit. |

### Link Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Preview](actions/get-link-preview.md) | read | Retrieves a link preview from Ritekit. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Auto-Hashtag Post](actions/auto-hashtag-post.md) | read | Retrieves auto-hashtagged text from Ritekit. |

### Text

| Action | Operation | Description |
| --- | --- | --- |
| [Auto-Emojify Text](actions/auto-emojify-text.md) | read | Retrieves auto-emojified text from Ritekit. |

