# <img src="https://images.mindcloud.co/apps/icons/scraping-bot_1776174991882.png" alt="ScrapingBot logo" width="28" height="28"> ScrapingBot: Universal API

ScrapingBot lets you scrape websites, generate text with ChatGPT, run Google searches, and query TikTok, Instagram, and Amazon data through the ScrapingBot API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapingBot/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scraping-bot.io
- **Vendor API docs:** https://scraping-bot.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Google Search](actions/google-search.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/google-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "best web scraping tools 2025"
  }
}'
```

## Actions (36)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Amazon ASIN to GTIN](actions/convert-amazon-asin-to-gtin.md) | read |  |
| [Generate ChatGPT Response](actions/generate-chat-gpt-response.md) | read |  |
| [Get Amazon Product Details](actions/get-amazon-product-details.md) | read |  |
| [Get Amazon Promo Code Details](actions/get-amazon-promo-code-details.md) | read |  |
| [Get Amazon Seller Profile](actions/get-amazon-seller-profile.md) | read |  |
| [Get Instagram Media by Shortcode](actions/get-instagram-media-by-shortcode.md) | read |  |
| [Get Instagram Media by URL](actions/get-instagram-media-by-url.md) | read |  |
| [Get Instagram User by ID](actions/get-instagram-user-by-id.md) | read |  |
| [Get Instagram User by Username](actions/get-instagram-user-by-username.md) | read |  |
| [Get TikTok Music Info](actions/get-tik-tok-music-info.md) | read |  |
| [Get TikTok User Profile](actions/get-tik-tok-user-profile.md) | read |  |
| [Get TikTok Video Information](actions/get-tik-tok-video-information.md) | read |  |
| [Google Search](actions/google-search.md) | read |  |
| [List Amazon Deal Products](actions/list-amazon-deal-products.md) | read |  |
| [List Amazon Deals](actions/list-amazon-deals.md) | read |  |
| [List Amazon Product Categories](actions/list-amazon-product-categories.md) | read |  |
| [List Amazon Product Offers](actions/list-amazon-product-offers.md) | read |  |
| [List Amazon Product Reviews](actions/list-amazon-product-reviews.md) | read |  |
| [List Amazon Products by Category](actions/list-amazon-products-by-category.md) | read |  |
| [List Amazon Seller Products](actions/list-amazon-seller-products.md) | read |  |
| [List Amazon Seller Reviews](actions/list-amazon-seller-reviews.md) | read |  |
| [List Amazon Top Product Reviews](actions/list-amazon-top-product-reviews.md) | read |  |
| [List Instagram Media Comments](actions/list-instagram-media-comments.md) | read |  |
| [List Instagram Tagged Posts](actions/list-instagram-tagged-posts.md) | read |  |
| [List Instagram User Posts](actions/list-instagram-user-posts.md) | read |  |
| [List Instagram User Reels](actions/list-instagram-user-reels.md) | read |  |
| [List TikTok Music Posts](actions/list-tik-tok-music-posts.md) | read |  |
| [List TikTok User Videos](actions/list-tik-tok-user-videos.md) | read |  |
| [List TikTok Video Comments](actions/list-tik-tok-video-comments.md) | read |  |
| [Scrape Website](actions/scrape-website.md) | read |  |
| [Search Amazon Products](actions/search-amazon-products.md) | read |  |
| [Search Instagram Hashtags](actions/search-instagram-hashtags.md) | read |  |
| [Search Instagram Places](actions/search-instagram-places.md) | read |  |
| [Search Instagram Users](actions/search-instagram-users.md) | read |  |
| [Search TikTok Users](actions/search-tik-tok-users.md) | read |  |
| [Search TikTok Videos](actions/search-tik-tok-videos.md) | read |  |

