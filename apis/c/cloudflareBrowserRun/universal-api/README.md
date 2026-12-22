# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-21-as-13_1776790398752.png" alt="Cloudflare Browser Run logo" width="28" height="28"> Cloudflare Browser Run: Universal API

Cloudflare Browser Run, formerly Browser Rendering, runs headless Chrome on Cloudflare's global network for Quick Actions, browser sessions, screenshots, PDFs, markdown extraction, crawling, and DevTools automation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudflareBrowserRun/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cloudflare.com/
- **Vendor API docs:** https://developers.cloudflare.com/browser-rendering/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Token](actions/verify-api-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudflareBrowserRun/actions/verify-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Token](actions/verify-api-token.md) | read | Verifies whether a Cloudflare API token works. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get HTML Content](actions/get-html-content.md) | read | Retrieves rendered HTML from Cloudflare Browser Run. |
| [Get JSON](actions/get-json.md) | read | Retrieves structured JSON from Cloudflare Browser Run. |
| [Get Links](actions/get-links.md) | read | Retrieves webpage links from Cloudflare Browser Run. |
| [Get Markdown](actions/get-markdown.md) | read | Retrieves webpage Markdown from Cloudflare Browser Run. |
| [Get Snapshot](actions/get-snapshot.md) | read | Retrieves a DOM snapshot from Cloudflare Browser Run. |
| [Scrape Elements](actions/scrape-elements.md) | read | Extracts page elements from Cloudflare Browser Run. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get PDF](actions/get-pdf.md) | read | Generates a webpage PDF in Cloudflare Browser Run. |
| [Get Screenshot](actions/get-screenshot.md) | read | Captures a webpage screenshot in Cloudflare Browser Run. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Crawl Job](actions/cancel-crawl-job.md) | delete | Cancels a crawl job in Cloudflare Browser Run. |
| [Create Crawl Job](actions/create-crawl-job.md) | create | Creates a crawl job in Cloudflare Browser Run. |
| [Get Crawl Result](actions/get-crawl-result.md) | read | Retrieves crawl job results from Cloudflare Browser Run. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Browser Target](actions/activate-browser-target.md) | update | Activates a browser target in Cloudflare Browser Run. |
| [Connect DevTools Page](actions/connect-devtools-page.md) | read | Retrieves DevTools page connection details from Cloudflare Browser Run. |
| [Get Browser Target](actions/get-browser-target.md) | read | Retrieves browser target details from Cloudflare Browser Run. |
| [List Browser Targets](actions/list-browser-targets.md) | read | Lists browser targets in Cloudflare Browser Run. |
| [Open Browser Tab](actions/open-browser-tab.md) | create | Opens a new browser tab in Cloudflare Browser Run. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Acquire Browser Session](actions/acquire-browser-session.md) | read | Retrieves an available browser session from Cloudflare Browser Run. |
| [Close Browser Session](actions/close-browser-session.md) | delete | Closes a browser session in Cloudflare Browser Run. |
| [Connect Browser Session](actions/connect-browser-session.md) | read | Retrieves browser session connection details from Cloudflare Browser Run. |
| [Create Browser Session](actions/create-browser-session.md) | create | Creates a browser session in Cloudflare Browser Run. |
| [Get Browser Session Details](actions/get-browser-session-details.md) | read | Retrieves browser session details from Cloudflare Browser Run. |
| [Get Browser Version](actions/get-browser-version.md) | read | Retrieves browser version details from Cloudflare Browser Run. |
| [List Browser Sessions](actions/list-browser-sessions.md) | read | Lists browser sessions in Cloudflare Browser Run. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get DevTools Protocol Schema](actions/get-devtools-protocol-schema.md) | read | Retrieves the DevTools protocol schema from Cloudflare Browser Run. |

