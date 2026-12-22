# <img src="https://images.mindcloud.co/apps/icons/oxylabs_1775668337428.png" alt="Oxylabs logo" width="28" height="28"> Oxylabs: Universal API

Oxylabs: Scrape search, shopping, video, and web data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oxylabs/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://oxylabs.io/products/scraper-api/web
- **Vendor API docs:** https://developers.oxylabs.io/scraping-solutions/web-scraper-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Google Web](actions/search-google-web.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oxylabs/actions/search-google-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (40)

### Ai

| Action | Operation | Description |
| --- | --- | --- |
| [Ask ChatGPT](actions/ask-chatgpt.md) | read | Retrieves ChatGPT prompt responses with Oxylabs. |
| [Ask Perplexity](actions/ask-perplexity.md) | read | Retrieves Perplexity prompt responses with Oxylabs. |

### Amazon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amazon Best Sellers](actions/get-amazon-best-sellers.md) | read | Retrieves Amazon Best Sellers data with Oxylabs. |
| [Get Amazon Pricing](actions/get-amazon-pricing.md) | read | Retrieves Amazon pricing data with Oxylabs. |
| [Get Amazon Product](actions/get-amazon-product.md) | read | Retrieves Amazon product details with Oxylabs. |
| [Get Amazon Seller](actions/get-amazon-seller.md) | read | Retrieves Amazon seller details with Oxylabs. |
| [Search Amazon](actions/search-amazon.md) | read | Searches Amazon product results with Oxylabs. |

### Best Buy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Best Buy Product](actions/get-best-buy-product.md) | read | Retrieves Best Buy product details with Oxylabs. |
| [Search Best Buy](actions/search-best-buy.md) | read | Searches Best Buy product results with Oxylabs. |

### Bing

| Action | Operation | Description |
| --- | --- | --- |
| [Search Bing](actions/search-bing.md) | read | Searches Bing web results with Oxylabs. |

### Ebay

| Action | Operation | Description |
| --- | --- | --- |
| [Get eBay Product](actions/get-ebay-product.md) | read | Retrieves eBay product details with Oxylabs. |
| [Search eBay](actions/search-ebay.md) | read | Searches eBay product results with Oxylabs. |

### Etsy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Etsy Product](actions/get-etsy-product.md) | read | Retrieves Etsy product details with Oxylabs. |
| [Search Etsy](actions/search-etsy.md) | read | Searches Etsy product results with Oxylabs. |

### Google

| Action | Operation | Description |
| --- | --- | --- |
| [Ask Google AI Mode](actions/ask-google-ai-mode.md) | read | Retrieves Google AI Mode responses with Oxylabs. |
| [Explore Google Trends](actions/explore-google-trends.md) | read | Retrieves Google Trends data with Oxylabs. |
| [Get Google Shopping Product](actions/get-google-shopping-product.md) | read | Retrieves Google Shopping product details with Oxylabs. |
| [Search Google Ads](actions/search-google-ads.md) | read | Searches Google ad results with Oxylabs. |
| [Search Google Images](actions/search-google-images.md) | read | Searches Google image results with Oxylabs. |
| [Search Google Lens](actions/search-google-lens.md) | read | Searches Google Lens results with Oxylabs. |
| [Search Google Local](actions/search-google-local.md) | read | Searches Google local results with Oxylabs. |
| [Search Google News](actions/search-google-news.md) | read | Searches Google News results with Oxylabs. |
| [Search Google Shopping](actions/search-google-shopping.md) | read | Searches Google Shopping results with Oxylabs. |
| [Search Google Travel Hotels](actions/search-google-travel-hotels.md) | read | Searches Google Travel hotel listings with Oxylabs. |
| [Search Google Web](actions/search-google-web.md) | read | Searches Google web results with Oxylabs. |

### Instacart

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instacart Product](actions/get-instacart-product.md) | read | Retrieves Instacart product details with Oxylabs. |
| [Search Instacart](actions/search-instacart.md) | read | Searches Instacart product results with Oxylabs. |

### Target

| Action | Operation | Description |
| --- | --- | --- |
| [Browse Target Category](actions/browse-target-category.md) | read | Retrieves Target category listings with Oxylabs. |
| [Get Target Product](actions/get-target-product.md) | read | Retrieves Target product details with Oxylabs. |
| [Search Target](actions/search-target.md) | read | Searches Target product results with Oxylabs. |

### Universal

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Universal URL](actions/fetch-universal-url.md) | read | Retrieves data from any public URL with Oxylabs. |

### Walmart

| Action | Operation | Description |
| --- | --- | --- |
| [Get Walmart Product](actions/get-walmart-product.md) | read | Retrieves Walmart product details with Oxylabs. |
| [Search Walmart](actions/search-walmart.md) | read | Searches Walmart product results with Oxylabs. |

### Youtube

| Action | Operation | Description |
| --- | --- | --- |
| [Check YouTube Trainability](actions/check-youtube-trainability.md) | read | Checks YouTube AI training permission status with Oxylabs. |
| [Get YouTube Channel](actions/get-youtube-channel.md) | read | Retrieves YouTube channel data with Oxylabs. |
| [Get YouTube Metadata](actions/get-youtube-metadata.md) | read | Retrieves YouTube video metadata with Oxylabs. |
| [Get YouTube Subtitles](actions/get-youtube-subtitles.md) | read | Retrieves YouTube subtitles data with Oxylabs. |
| [Get YouTube Suggestions](actions/get-youtube-suggestions.md) | read | Retrieves YouTube search suggestions with Oxylabs. |
| [Get YouTube Transcript](actions/get-youtube-transcript.md) | read | Retrieves YouTube transcript data with Oxylabs. |
| [Search YouTube](actions/search-youtube.md) | read | Searches YouTube search results with Oxylabs. |

