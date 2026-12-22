# <img src="https://images.mindcloud.co/apps/icons/crawlbase_1776186574919.png" alt="Crawlbase logo" width="28" height="28"> Crawlbase: Universal API

Crawlbase provides crawling, scraping, screenshot, storage, account usage, and structured data extraction APIs for retrieving web data through Crawlbase infrastructure.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crawlbase/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crawlbase.com
- **Vendor API docs:** https://crawlbase.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Agents](actions/get-user-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-user-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Usage](actions/get-account-usage.md) | read | Retrieves account usage statistics from Crawlbase. |

### Airbnb Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Airbnb Search Results](actions/scrape-airbnb-search-results.md) | read | Retrieves Airbnb search results from Crawlbase. |

### Aliexpress Product

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape AliExpress Product](actions/scrape-aliexpress-product.md) | read | Retrieves AliExpress product data from Crawlbase. |

### Aliexpress Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape AliExpress Search Results](actions/scrape-aliexpress-search-results.md) | read | Retrieves AliExpress search results from Crawlbase. |

### Amazon Best Sellers

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Amazon Best Sellers](actions/scrape-amazon-best-sellers.md) | read | Retrieves Amazon best-seller listings from Crawlbase. |

### Amazon New Releases

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Amazon New Releases](actions/scrape-amazon-new-releases.md) | read | Retrieves Amazon new-release listings from Crawlbase. |

### Amazon Offer Listing

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Amazon Offer Listings](actions/scrape-amazon-offer-listings.md) | read | Retrieves Amazon offer listings from Crawlbase. |

### Amazon Product Details

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Amazon Product Details](actions/scrape-amazon-product-details.md) | read | Retrieves Amazon product details from Crawlbase. |

### Amazon Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Amazon Search Results](actions/scrape-amazon-search-results.md) | read | Retrieves Amazon search results from Crawlbase. |

### Bestbuy Product Details

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape BestBuy Product Details](actions/scrape-bestbuy-product-details.md) | read | Retrieves Best Buy product details from Crawlbase. |

### Bestbuy Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape BestBuy Search Results](actions/scrape-bestbuy-search-results.md) | read | Retrieves Best Buy search results from Crawlbase. |

### Bing Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Bing Search Results](actions/scrape-bing-search-results.md) | read | Retrieves Bing search results from Crawlbase. |

### Crawled Page

| Action | Operation | Description |
| --- | --- | --- |
| [Crawl URL](actions/crawl-url.md) | read | Retrieves a crawled page from Crawlbase. |

### Ebay Product

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Ebay Product](actions/scrape-ebay-product.md) | read | Retrieves eBay product data from Crawlbase. |

### Ebay Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Ebay Search Results](actions/scrape-ebay-search-results.md) | read | Retrieves eBay search results from Crawlbase. |

### Ebay Seller Shop

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Ebay Seller Shop](actions/scrape-ebay-seller-shop.md) | read | Retrieves an eBay seller shop from Crawlbase. |

### Eventbrite Event Details

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Eventbrite Event Details](actions/scrape-eventbrite-event-details.md) | read | Retrieves Eventbrite event details from Crawlbase. |

### Eventbrite Events List

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Eventbrite Events List](actions/scrape-eventbrite-events-list.md) | read | Retrieves Eventbrite event listings from Crawlbase. |

### Extracted Email

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Emails From Page](actions/extract-emails-from-page.md) | read | Retrieves email addresses from a page with Crawlbase. |

### G2 Product Reviews

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape G2 Product Reviews](actions/scrape-g2-product-reviews.md) | read | Retrieves G2 product reviews from Crawlbase. |

### Generic Extracted Content

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Generic Page Content](actions/extract-generic-page-content.md) | read | Retrieves generic page content from Crawlbase. |

### Google Product Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Google Product Offers](actions/scrape-google-product-offers.md) | read | Retrieves Google product offers from Crawlbase. |

### Google Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Google Search Results](actions/scrape-google-search-results.md) | read | Retrieves Google search results from Crawlbase. |

### Immobilienscout24 Property

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Immobilienscout24 Property](actions/scrape-immobilienscout24-property.md) | read | Retrieves Immobilienscout24 property data from Crawlbase. |

### Linkedin Company

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape LinkedIn Company](actions/scrape-linkedin-company.md) | read | Retrieves LinkedIn company data from Crawlbase. |

### Linkedin Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape LinkedIn Feed](actions/scrape-linkedin-feed.md) | read | Retrieves LinkedIn feed data from Crawlbase. |

### Linkedin Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape LinkedIn Profile](actions/scrape-linkedin-profile.md) | read | Retrieves a LinkedIn profile from Crawlbase. |

### Quora Question

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Quora Question](actions/scrape-quora-question.md) | read | Retrieves Quora question data from Crawlbase. |

### Shein Product

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Shein Product](actions/scrape-shein-product.md) | read | Retrieves Shein product data from Crawlbase. |

### Storage Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Storage Total Count](actions/get-storage-total-count.md) | read | Retrieves the total storage item count from Crawlbase. |

### Storage Item

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Storage Bulk Items](actions/fetch-storage-bulk-items.md) | read | Retrieves stored pages in bulk from Crawlbase. |
| [Get Storage Item](actions/get-storage-item.md) | read | Retrieves a stored page from Crawlbase. |

### Storage Rid

| Action | Operation | Description |
| --- | --- | --- |
| [List Storage RIDs](actions/list-storage-rids.md) | read | Retrieves storage record IDs from Crawlbase. |

### Tiktok Product

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape TikTok Product](actions/scrape-tiktok-product.md) | read | Retrieves TikTok product data from Crawlbase. |

### Tiktok Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape TikTok Profile](actions/scrape-tiktok-profile.md) | read | Retrieves a TikTok profile from Crawlbase. |

### Tiktok Shop

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape TikTok Shop](actions/scrape-tiktok-shop.md) | read | Retrieves TikTok shop data from Crawlbase. |

### User Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Agents](actions/get-user-agents.md) | read | Retrieves random user-agent strings from Crawlbase. |

### Walmart Category

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Walmart Category](actions/scrape-walmart-category.md) | read | Retrieves Walmart category data from Crawlbase. |

### Walmart Product Details

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Walmart Product Details](actions/scrape-walmart-product-details.md) | read | Retrieves Walmart product details from Crawlbase. |

### Walmart Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Walmart Search Results](actions/scrape-walmart-search-results.md) | read | Retrieves Walmart search results from Crawlbase. |

