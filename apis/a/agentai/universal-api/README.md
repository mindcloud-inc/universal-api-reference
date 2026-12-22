# <img src="https://images.mindcloud.co/apps/icons/agentai_1775849112783.png" alt="Agent.ai logo" width="28" height="28"> Agent.ai: Universal API

Research the web, enrich data, and generate AI outputs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agentai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://agent.ai
- **Vendor API docs:** https://docs.agent.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Web Page Content](actions/get-web-page-content.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-web-page-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (24)

### Agent Run

| Action | Operation | Description |
| --- | --- | --- |
| [Invoke Agent](actions/invoke-agent.md) | create | Invokes an agent in Agent.ai with input or a prompt. |

### Ai Response

| Action | Operation | Description |
| --- | --- | --- |
| [Use GenAI](actions/use-genai.md) | create | Creates AI-generated text in Agent.ai from instructions. |

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Text To Speech](actions/convert-text-to-speech.md) | create | Creates a speech audio file from text in Agent.ai. |

### Bluesky Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bluesky Posts](actions/get-bluesky-posts.md) | read | Retrieves Bluesky posts from Agent.ai by handle. |
| [Search Bluesky Posts](actions/search-bluesky-posts.md) | read | Finds Bluesky posts in Agent.ai by query. |

### Company Data

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Company Data](actions/enrich-company-data.md) | read | Retrieves enriched company data from Agent.ai by domain. |

### Company Earnings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Earnings Info](actions/get-company-earnings-info.md) | read | Retrieves company earnings information from Agent.ai by stock symbol. |

### Company Financial Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Financial Profile](actions/get-company-financial-profile.md) | read | Retrieves company financial profiles from Agent.ai by stock symbol. |

### Domain Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Information](actions/get-domain-information.md) | read | Retrieves domain registration data from Agent.ai by domain. |

### Google News Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google News Data](actions/get-google-news-data.md) | read | Finds Google News articles in Agent.ai by query. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image](actions/generate-image.md) | create | Creates an AI-generated image in Agent.ai. |

### Instagram Follower

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instagram Followers](actions/get-instagram-followers.md) | read | Retrieves Instagram followers from Agent.ai by username. |

### Instagram Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instagram Profile](actions/get-instagram-profile.md) | read | Retrieves an Instagram profile from Agent.ai by username. |

### Linkedin Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Activity](actions/get-linkedin-activity.md) | read | Retrieves LinkedIn posts from Agent.ai by profile URL. |

### Linkedin Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Profile](actions/get-linkedin-profile.md) | read | Retrieves a LinkedIn profile from Agent.ai by handle. |

### Linkedin Profile Slug

| Action | Operation | Description |
| --- | --- | --- |
| [Find LinkedIn Profile](actions/find-linkedin-profile.md) | read | Finds a LinkedIn profile slug in Agent.ai. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Results](actions/get-search-results.md) | read | Finds Google or YouTube results in Agent.ai by query. |

### Tweet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recent Tweets](actions/get-recent-tweets.md) | read | Retrieves recent tweets from Agent.ai by Twitter handle. |

### Twitter User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Twitter Users](actions/get-twitter-users.md) | read | Finds Twitter user profiles in Agent.ai by keywords. |

### Web Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Web Page Content](actions/get-web-page-content.md) | read | Retrieves web page text from Agent.ai by URL or domain. |

### Web Page Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Web Page Screenshot](actions/capture-web-page-screenshot.md) | read | Captures a web page screenshot in Agent.ai by URL. |

### Youtube Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Channel Data](actions/get-youtube-channel-data.md) | read | Retrieves YouTube channel data from Agent.ai by channel or video URL. |

### Youtube Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Search Results](actions/get-youtube-search-results.md) | read | Finds YouTube search results in Agent.ai by query. |

### Youtube Video Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Video Transcript](actions/get-youtube-video-transcript.md) | read | Retrieves a YouTube transcript from Agent.ai by video URL. |

