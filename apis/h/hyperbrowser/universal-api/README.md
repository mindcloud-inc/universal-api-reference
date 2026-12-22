# <img src="https://images.mindcloud.co/apps/icons/hyperbrowser_1774291749161.png" alt="Hyperbrowser logo" width="28" height="28"> Hyperbrowser: Universal API

Browse, scrape, search, and automate the web

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hyperbrowser/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hyperbrowser.ai
- **Vendor API docs:** https://www.hyperbrowser.ai/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Web Page](actions/fetch-web-page.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/fetch-web-page/run" \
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

### Browser Use Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Browser Use Task Status and Results](actions/get-browser-use-task-status-and-results.md) | read |  |
| [Start Browser Use Task](actions/start-browser-use-task.md) | create |  |
| [Stop Browser Use Task](actions/stop-browser-use-task.md) | update |  |

### Crawl Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crawl Job Status and Results](actions/get-crawl-job-status-and-results.md) | read |  |
| [Start Crawl Job](actions/start-crawl-job.md) | create |  |

### Extract Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extract Job Status and Results](actions/get-extract-job-status-and-results.md) | read |  |
| [Start Extract Job](actions/start-extract-job.md) | create |  |

### Hyperagent Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get HyperAgent Task Status and Results](actions/get-hyperagent-task-status-and-results.md) | read |  |
| [Start HyperAgent Task](actions/start-hyperagent-task.md) | create |  |
| [Stop HyperAgent Task](actions/stop-hyperagent-task.md) | update |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create |  |
| [Delete Profile](actions/delete-profile.md) | delete |  |
| [Get Profile](actions/get-profile.md) | read |  |
| [List Profiles](actions/list-profiles.md) | read |  |

### Scrape Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scrape Job](actions/create-scrape-job.md) | create |  |
| [Get Scrape Job Status and Result](actions/get-scrape-job-status-and-result.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search the Web](actions/search-the-web.md) | read |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create |  |
| [Get Session](actions/get-session.md) | read |  |
| [List Sessions](actions/list-sessions.md) | read |  |
| [Stop Session](actions/stop-session.md) | update |  |

### Web Crawl Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Web Crawl Job Results](actions/get-web-crawl-job-results.md) | read |  |
| [Start Web Crawl Job](actions/start-web-crawl-job.md) | create |  |

### Web Page

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Web Page](actions/fetch-web-page.md) | read |  |

