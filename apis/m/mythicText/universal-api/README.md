# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-31-141658_1774977450236.png" alt="Mythic Text logo" width="28" height="28"> Mythic Text: Universal API

Transform Markdown into polished HTML and channel-specific output for Gmail, Google Docs, WordPress, web pages, and branded content workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mythicText/latest
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mythictext.com
- **Vendor API docs:** https://mythictext.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Connection Check](actions/connection-check.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mythicText/actions/connection-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Connection Check](actions/connection-check.md) | read |  |
| [Convert Blog Post To HTML](actions/convert-blog-post-to-html.md) | read |  |
| [Convert Blog Post To WordPress](actions/convert-blog-post-to-word-press.md) | read |  |
| [Convert Branded Document (Slate Palette)](actions/convert-branded-document-slate-palette.md) | read |  |
| [Convert Branded Email (Ocean Palette)](actions/convert-branded-email-ocean-palette.md) | read |  |
| [Convert Branded Newsletter (Sunset Palette)](actions/convert-branded-newsletter-sunset-palette.md) | read |  |
| [Convert Branded Web Page (Forest Palette)](actions/convert-branded-web-page-forest-palette.md) | read |  |
| [Convert Campaign Copy To HTML](actions/convert-campaign-copy-to-html.md) | read |  |
| [Convert Case Study To HTML](actions/convert-case-study-to-html.md) | read |  |
| [Convert Executive Summary To PDF Layout](actions/convert-executive-summary-to-pdf-layout.md) | read |  |
| [Convert Knowledge Base Article To HTML](actions/convert-knowledge-base-article-to-html.md) | read |  |
| [Convert Knowledge Base Article To WordPress](actions/convert-knowledge-base-article-to-word-press.md) | read |  |
| [Convert Landing Page Copy To HTML](actions/convert-landing-page-copy-to-html.md) | read |  |
| [Convert Markdown](actions/convert-markdown.md) | read |  |
| [Convert Markdown To Email](actions/convert-markdown-to-email.md) | read |  |
| [Convert Markdown To Gmail](actions/convert-markdown-to-gmail.md) | read |  |
| [Convert Markdown To Google Docs](actions/convert-markdown-to-google-docs.md) | read |  |
| [Convert Markdown To HTML](actions/convert-markdown-to-html.md) | read |  |
| [Convert Markdown To Markdown](actions/convert-markdown-to-markdown.md) | read |  |
| [Convert Markdown To PDF Layout](actions/convert-markdown-to-pdf-layout.md) | read |  |
| [Convert Markdown To Web](actions/convert-markdown-to-web.md) | read |  |
| [Convert Markdown To WordPress](actions/convert-markdown-to-word-press.md) | read |  |
| [Convert Newsletter To Email](actions/convert-newsletter-to-email.md) | read |  |
| [Convert Newsletter To Gmail](actions/convert-newsletter-to-gmail.md) | read |  |
| [Convert Newsletter To Google Docs](actions/convert-newsletter-to-google-docs.md) | read |  |
| [Convert Press Release To HTML](actions/convert-press-release-to-html.md) | read |  |
| [Convert Product Launch Email To Gmail](actions/convert-product-launch-email-to-gmail.md) | read |  |
| [Convert Proposal To Google Docs](actions/convert-proposal-to-google-docs.md) | read |  |
| [Convert Release Notes To Email](actions/convert-release-notes-to-email.md) | read |  |
| [Convert Sales Enablement Doc To Google Docs](actions/convert-sales-enablement-doc-to-google-docs.md) | read |  |
| [Convert Web Announcement To Web](actions/convert-web-announcement-to-web.md) | read |  |

