# <img src="https://images.mindcloud.co/apps/icons/s-eogpt_1775769563728.png" alt="SEO GPT logo" width="28" height="28"> SEO GPT: Universal API

Generate SEO titles and short-form marketing copy from keywords, brands, and target page URLs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sEOGPT/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seovendor.co/seo-gpt/
- **Vendor API docs:** https://seovendor.co/new-seo-gpt-chrome-plugin-released/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate SEO Title](actions/generate-seo-title.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sEOGPT/actions/generate-seo-title/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "kw": "best running shoes"
  }
}'
```

## Actions (20)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Article Topic](actions/generate-article-topic.md) | read |  |
| [Generate Conclusion](actions/generate-conclusion.md) | read |  |
| [Generate Facebook Post](actions/generate-facebook-post.md) | read |  |
| [Generate FAQ](actions/generate-faq.md) | read |  |
| [Generate Feature List](actions/generate-feature-list.md) | read |  |
| [Generate Google Ad Description](actions/generate-google-ad-description.md) | read |  |
| [Generate Google Ad Title](actions/generate-google-ad-title.md) | read |  |
| [Generate H1 Title](actions/generate-h1-title.md) | read |  |
| [Generate Idea List](actions/generate-idea-list.md) | read |  |
| [Generate Introduction](actions/generate-introduction.md) | read |  |
| [Generate Keyword Ideas](actions/generate-keyword-ideas.md) | read |  |
| [Generate LinkedIn Post](actions/generate-linked-in-post.md) | read |  |
| [Generate Long-tail Keyword](actions/generate-long-tail-keyword.md) | read |  |
| [Generate Meta Description](actions/generate-meta-description.md) | read |  |
| [Generate Product Description](actions/generate-product-description.md) | read |  |
| [Generate Product Overview](actions/generate-product-overview.md) | read |  |
| [Generate Product Title](actions/generate-product-title.md) | read |  |
| [Generate Related Keyword](actions/generate-related-keyword.md) | read |  |
| [Generate SEO Title](actions/generate-seo-title.md) | read |  |
| [Generate Twitter Post](actions/generate-twitter-post.md) | read |  |

