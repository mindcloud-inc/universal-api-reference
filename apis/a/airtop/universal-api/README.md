# <img src="https://images.mindcloud.co/apps/icons/airtop_1774292191378.png" alt="Airtop logo" width="28" height="28"> Airtop: Universal API

Automate browser sessions, web interactions, and AI extraction

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airtop/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.airtop.ai
- **Vendor API docs:** https://docs.airtop.ai/api-reference/airtop-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sessions](actions/list-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airtop/actions/list-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Filler Automation](actions/create-form-filler-automation.md) | create | Creates a form-filler automation synchronously in Airtop. |
| [Fill Form With Automation](actions/fill-form-with-automation.md) | update | Fills a form synchronously with an Airtop automation. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a new file in Airtop. |
| [Push File To Session](actions/push-file-to-session.md) | update | Pushes a file to one or more Airtop sessions. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new session in Airtop. |
| [Get Session Info](actions/get-session-info.md) | read | Retrieves session details from Airtop by ID. |
| [List Sessions](actions/list-sessions.md) | read | Finds sessions in Airtop by ID or status. |
| [Save Profile On Termination](actions/save-profile-on-termination.md) | update | Saves a named profile when an Airtop session terminates. |
| [Terminate Session](actions/terminate-session.md) | delete | Terminates an existing session in Airtop. |

### Window

| Action | Operation | Description |
| --- | --- | --- |
| [Click](actions/click.md) | update | Clicks an element in a specific Airtop window. |
| [Create Window](actions/create-window.md) | create | Creates a new browser window in Airtop. |
| [File Input](actions/file-input.md) | update | Uploads a file in a specific Airtop window. |
| [Get Window Info](actions/get-window-info.md) | read | Retrieves browser window details from Airtop. |
| [List Windows](actions/list-windows.md) | read | Retrieves browser windows from an Airtop session. |
| [Load URL](actions/load-url.md) | update | Loads a specified URL in an Airtop window. |
| [Monitor For Condition](actions/monitor-for-condition.md) | read | Monitors an Airtop window for a condition. |
| [Prompt Content](actions/prompt-content.md) | read | Queries Airtop window content from a prompt. Deprecated; use Query a Page instead. |
| [Query a Page](actions/query-page.md) | read | Queries Airtop window content with a prompt. |
| [Query a Page With Pagination](actions/query-page-with-pagination.md) | read | Queries Airtop window content with pagination. |
| [Scrape Content](actions/scrape-content.md) | read | Scrapes content from an Airtop window. |
| [Scroll](actions/scroll.md) | update | Scrolls within a specific Airtop window. |
| [Summarize Content](actions/summarize-content.md) | read | Summarizes Airtop window content. Deprecated; use Query a Page instead. |
| [Take Screenshot](actions/take-screenshot.md) | read | Takes a screenshot of an Airtop window. |
| [Type](actions/type.md) | update | Types text in a specific Airtop window. |

