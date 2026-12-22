# <img src="https://images.mindcloud.co/apps/icons/llmlayer-icon_1775764426396.png" alt="LLMLayer logo" width="28" height="28"> LLMLayer: Universal API

Web-aware AI and content extraction platform. Search the web, generate grounded answers, scrape websites, map sites, crawl pages, extract YouTube transcripts, and read PDFs through the LLMLayer API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lLMLayer/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://llmlayer.dev
- **Vendor API docs:** https://docs.llmlayer.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Web](actions/search-web.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Search query"
  }
}'
```

## Actions (31)

### Answer Result

| Action | Operation | Description |
| --- | --- | --- |
| [Answer in HTML](actions/answer-in-html.md) | read | Retrieves a web-enhanced HTML answer from LLMLayer. |
| [Answer in JSON](actions/answer-in-json.md) | read | Retrieves a web-enhanced JSON answer from LLMLayer. |
| [Answer in Markdown](actions/answer-in-markdown.md) | read | Retrieves a web-enhanced markdown answer from LLMLayer. |
| [Answer in Spanish](actions/answer-in-spanish.md) | read | Retrieves a Spanish web-enhanced answer from LLMLayer. |
| [Answer News Question](actions/answer-news-question.md) | read | Retrieves a news-based answer from LLMLayer. |
| [Answer Question](actions/answer-question.md) | read | Retrieves a web-enhanced answer from LLMLayer. |
| [Answer with Domain Filter](actions/answer-with-domain-filter.md) | read | Retrieves a domain-filtered answer from LLMLayer. |
| [Answer with Images](actions/answer-with-images.md) | read | Retrieves a web-enhanced answer with images from LLMLayer. |
| [Answer with Sources](actions/answer-with-sources.md) | read | Retrieves a web-enhanced answer with sources from LLMLayer. |
| [Fast Answer](actions/fast-answer.md) | read | Retrieves a fast web-enhanced answer from LLMLayer. |

### Crawl Result

| Action | Operation | Description |
| --- | --- | --- |
| [Crawl Website](actions/crawl-website.md) | read | Streams crawled website pages from LLMLayer. |
| [Crawl Website Deep](actions/crawl-website-deep.md) | read | Streams deeply crawled website pages from LLMLayer. |
| [Crawl Website Main Content](actions/crawl-website-main-content.md) | read | Streams crawled main website content from LLMLayer. |

### Map Result

| Action | Operation | Description |
| --- | --- | --- |
| [Map Website URLs](actions/map-website-urls.md) | read | Retrieves discovered website URLs from LLMLayer. |
| [Map Website with Subdomains](actions/map-website-with-subdomains.md) | read | Retrieves discovered website and subdomain URLs from LLMLayer. |
| [Search Website URLs](actions/search-website-urls.md) | read | Finds website URLs in LLMLayer by search term. |

### Pdf Result

| Action | Operation | Description |
| --- | --- | --- |
| [Extract PDF Content](actions/extract-pdf-content.md) | read | Retrieves extracted text from a PDF in LLMLayer. |

### Scrape Result

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Website Screenshot](actions/capture-website-screenshot.md) | read | Captures a website screenshot with LLMLayer. |
| [Scrape Main Content Markdown](actions/scrape-main-content-markdown.md) | read | Retrieves scraped main website content as markdown from LLMLayer. |
| [Scrape Rich Content](actions/scrape-rich-content.md) | read | Retrieves scraped markdown with images and links from LLMLayer. |
| [Scrape Website HTML](actions/scrape-website-html.md) | read | Retrieves scraped website content as HTML from LLMLayer. |
| [Scrape Website Markdown](actions/scrape-website-markdown.md) | read | Retrieves scraped website content as markdown from LLMLayer. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Images](actions/search-images.md) | read | Searches images in LLMLayer for raw results. |
| [Search News](actions/search-news.md) | read | Searches news in LLMLayer for raw results. |
| [Search Scholar](actions/search-scholar.md) | read | Searches scholarly sources in LLMLayer for raw results. |
| [Search Shopping](actions/search-shopping.md) | read | Searches shopping in LLMLayer for raw results. |
| [Search Videos](actions/search-videos.md) | read | Searches videos in LLMLayer for raw results. |
| [Search Web](actions/search-web.md) | read | Searches the web in LLMLayer for raw results. |
| [Search Web with Domain Filter](actions/search-web-with-domain-filter.md) | read | Searches the web in LLMLayer with domain filters. |

### Youtube Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Transcript](actions/get-youtube-transcript.md) | read | Retrieves a YouTube transcript from LLMLayer. |
| [Get YouTube Transcript by Language](actions/get-youtube-transcript-by-language.md) | read | Retrieves a YouTube transcript by language from LLMLayer. |

