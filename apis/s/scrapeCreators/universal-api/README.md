# <img src="https://images.mindcloud.co/apps/icons/favicon-4_1775817987722.png" alt="Scrape Creators logo" width="28" height="28"> Scrape Creators: Universal API

Scrape social media profiles, videos, ads, and creator data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapeCreators/latest
- **Category:** Marketing / Social Media
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scrapecreators.com
- **Vendor API docs:** https://docs.scrapecreators.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves your Scrape Creators credit balance. |

### Facebook Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Facebook Profile](actions/get-facebook-profile.md) | read | Retrieves a Facebook profile from Scrape Creators. |

### Google Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google Search Results](actions/get-google-search-results.md) | read | Retrieves Google search results from Scrape Creators. |

### Instagram Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instagram Basic Profile](actions/get-instagram-basic-profile.md) | read | Retrieves an Instagram basic profile from Scrape Creators. |

### Linkedin Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Company Page](actions/get-linked-in-company-page.md) | read | Retrieves a LinkedIn company page from Scrape Creators. |

### Linkedin Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get LinkedIn Profile](actions/get-linked-in-profile.md) | read | Retrieves a LinkedIn profile from Scrape Creators. |

### Linkme Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Linkme Profile](actions/get-linkme-profile.md) | read | Retrieves a Linkme profile by URL from Scrape Creators. |

### Linktree Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Linktree Page](actions/get-linktree-page.md) | read | Retrieves a Linktree page from Scrape Creators. |

### Snapchat Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Snapchat User Profile](actions/get-snapchat-user-profile.md) | read | Retrieves a Snapchat user profile from Scrape Creators. |

### Threads Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Threads Profile](actions/get-threads-profile.md) | read | Retrieves a Threads profile from Scrape Creators. |

### Tiktok Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get TikTok Profile](actions/get-tik-tok-profile.md) | read | Retrieves a TikTok profile from Scrape Creators. |

### Tiktok Song

| Action | Operation | Description |
| --- | --- | --- |
| [Get TikTok Song Details](actions/get-tik-tok-song-details.md) | read | Retrieves TikTok song details from Scrape Creators. |

### Tiktok Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get TikTok Transcript](actions/get-tik-tok-transcript.md) | read | Retrieves a TikTok video transcript from Scrape Creators. |

### Tiktok Trending Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get TikTok Trending Feed](actions/get-tik-tok-trending-feed.md) | read | Retrieves TikTok trending feed items from Scrape Creators. |

### Tiktok Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get TikTok Video Info](actions/get-tik-tok-video-info.md) | read | Retrieves TikTok video details from Scrape Creators. |

### Twitter Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Twitter Profile](actions/get-twitter-profile.md) | read | Retrieves a Twitter profile from Scrape Creators. |

### Youtube Short

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Trending Shorts](actions/get-you-tube-trending-shorts.md) | read | Retrieves trending YouTube Shorts from Scrape Creators. |

### Youtube Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Transcript](actions/get-you-tube-transcript.md) | read | Retrieves a YouTube video transcript from Scrape Creators. |

### Youtube Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Video Details](actions/get-you-tube-video-details.md) | read | Retrieves YouTube video or Short details from Scrape Creators. |

