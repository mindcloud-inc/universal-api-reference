# <img src="https://images.mindcloud.co/apps/icons/scrapeless_1775750856021.png" alt="Scrapeless logo" width="28" height="28"> Scrapeless: Universal API

Scrape websites, manage browser sessions, and extract structured data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapeless/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.scrapeless.com
- **Vendor API docs:** https://apidocs.scrapeless.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### 1password Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Configure 1Password Integration](actions/configure-1password-integration.md) | update | Updates the 1Password integration in Scrapeless. |
| [Revoke 1Password Authorization](actions/revoke-1password-authorization.md) | delete | Deletes the 1Password authorization from Scrapeless. |

### 1password Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Get 1Password Secret](actions/get-1password-secret.md) | read | Retrieves a 1Password secret from Scrapeless. |
| [Get 1Password Secrets](actions/get-1password-secrets.md) | read | Retrieves 1Password secrets from Scrapeless. |

### Browser Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Browser Extension](actions/delete-browser-extension.md) | delete | Deletes a browser extension from Scrapeless. |
| [Get Browser Extension](actions/get-browser-extension.md) | read | Retrieves a browser extension from Scrapeless. |
| [List Browser Extensions](actions/list-browser-extensions.md) | read | Retrieves browser extensions from Scrapeless. |
| [Update Browser Extension](actions/update-browser-extension.md) | update | Updates an existing browser extension in Scrapeless. |
| [Upload Browser Extension](actions/upload-browser-extension.md) | create | Uploads a browser extension to Scrapeless. |

### Browser Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Browser Profile](actions/create-browser-profile.md) | create | Creates a new browser profile in Scrapeless. |
| [Delete Browser Profile](actions/delete-browser-profile.md) | delete | Deletes a browser profile from Scrapeless. |
| [Get Browser Profile](actions/get-browser-profile.md) | read | Retrieves a browser profile from Scrapeless. |
| [List Browser Profiles](actions/list-browser-profiles.md) | read | Retrieves browser profiles from Scrapeless. |
| [Update Browser Profile](actions/update-browser-profile.md) | update | Updates an existing browser profile in Scrapeless. |

### Browser Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Browser Session Task](actions/create-browser-session-task.md) | create | Creates a browser session task in Scrapeless. |
| [Get Browser Session Live URL](actions/get-browser-session-live-url.md) | read | Retrieves a browser session live URL from Scrapeless. |
| [List Running Browser Sessions](actions/list-running-browser-sessions.md) | read | Retrieves running browser sessions from Scrapeless. |

### Browser Signal

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Browser Signals](actions/clear-browser-signals.md) | delete | Deletes browser signals from Scrapeless. |
| [Get Browser Signal Stats](actions/get-browser-signal-stats.md) | read | Retrieves browser signal stats from Scrapeless. |
| [List Browser Signals](actions/list-browser-signals.md) | read | Retrieves browser signals from Scrapeless. |
| [Send Browser Signal](actions/send-browser-signal.md) | create | Creates a browser signal in Scrapeless. |

### Crawl Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Crawl Job](actions/cancel-crawl-job.md) | delete | Deletes a crawl job from Scrapeless. |
| [Create Crawl Job](actions/create-crawl-job.md) | create | Creates a new crawl job in Scrapeless. |
| [Get Crawl Job Errors](actions/get-crawl-job-errors.md) | read | Retrieves crawl job errors from Scrapeless. |
| [Get Crawl Job Status](actions/get-crawl-job-status.md) | read | Retrieves a crawl job status from Scrapeless. |

### Scrape Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Batch Scrape Job](actions/cancel-batch-scrape-job.md) | delete | Deletes a batch scrape job from Scrapeless. |
| [Create Batch Scrape Job](actions/create-batch-scrape-job.md) | create | Creates a new batch scrape job in Scrapeless. |
| [Create Scrape Job](actions/create-scrape-job.md) | create | Creates a new scrape job in Scrapeless. |
| [Get Batch Scrape Job Errors](actions/get-batch-scrape-job-errors.md) | read | Retrieves batch scrape job errors from Scrapeless. |
| [Get Batch Scrape Job Status](actions/get-batch-scrape-job-status.md) | read | Retrieves a batch scrape job status from Scrapeless. |
| [Get Scrape Job Status](actions/get-scrape-job-status.md) | read | Retrieves a scrape job status from Scrapeless. |

### Scraper Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scraper Task](actions/create-scraper-task.md) | create | Creates a new scraper task in Scrapeless. |
| [Get Scraper Result](actions/get-scraper-result.md) | read | Retrieves a scraper result from Scrapeless. |

### Team Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team Credential](actions/create-team-credential.md) | create | Creates a new team credential in Scrapeless. |
| [Delete Team Credential](actions/delete-team-credential.md) | delete | Deletes a team credential from Scrapeless. |
| [Get Team Credential](actions/get-team-credential.md) | read | Retrieves a team credential from Scrapeless. |
| [Update Team Credential](actions/update-team-credential.md) | update | Updates an existing team credential in Scrapeless. |

### Unlocker Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create JS Render Request](actions/create-js-render-request.md) | create | Creates a JS render request in Scrapeless. |
| [Create Web Unlocker Request](actions/create-web-unlocker-request.md) | create | Creates a web unlocker request in Scrapeless. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user information from Scrapeless. |

