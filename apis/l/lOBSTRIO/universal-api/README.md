# <img src="https://images.mindcloud.co/apps/icons/lobstr-icon_1776878807798.png" alt="LOBSTR.IO logo" width="28" height="28"> LOBSTR.IO: Universal API

Configure crawlers, launch scraping runs, and collect structured results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lOBSTRIO/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lobstr.io
- **Vendor API docs:** https://docs.lobstr.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Crawlers](actions/list-crawlers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/list-crawlers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Check Sync Status](actions/check-sync-status.md) | read | Retrieves sync task status from LOBSTR.IO. |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from LOBSTR.IO. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from LOBSTR.IO. |
| [Refresh Cookies](actions/refresh-cookies.md) | update | Refreshes account cookies in LOBSTR.IO. |
| [Sync Account](actions/sync-account.md) | create | Synchronizes an account in LOBSTR.IO using cookies. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crawler Attributes](actions/get-crawler-attributes.md) | read | Retrieves crawler attributes from LOBSTR.IO. |
| [Get Crawler Details](actions/get-crawler-details.md) | read | Retrieves crawler details from LOBSTR.IO. |
| [Get Crawler Parameters](actions/get-crawler-parameters.md) | read | Retrieves crawler parameters from LOBSTR.IO. |
| [List Crawlers](actions/list-crawlers.md) | read | Retrieves crawlers from LOBSTR.IO. |

### Data Syncs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Squid](actions/create-squid.md) | create | Creates a new squid in LOBSTR.IO. |
| [Delete Squid](actions/delete-squid.md) | delete | Deletes an existing squid from LOBSTR.IO. |
| [Get Squid Details](actions/get-squid-details.md) | read | Retrieves squid details from LOBSTR.IO. |
| [List Squids](actions/list-squids.md) | read | Retrieves squids from LOBSTR.IO. |
| [Update Squid](actions/update-squid.md) | update | Updates an existing squid in LOBSTR.IO. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Results](actions/get-results.md) | read | Retrieves results from LOBSTR.IO. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tasks](actions/add-tasks.md) | create | Creates new tasks in LOBSTR.IO. |
| [Check Upload Status](actions/check-upload-status.md) | read | Retrieves upload task status from LOBSTR.IO. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from LOBSTR.IO. |
| [Upload Tasks](actions/upload-tasks.md) | create | Uploads tasks to LOBSTR.IO from a file. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves your user profile from LOBSTR.IO. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Run](actions/get-run.md) | read | Retrieves a run from LOBSTR.IO. |
| [Get Run Stats](actions/get-run-stats.md) | read | Retrieves run stats from LOBSTR.IO. |
| [List Runs](actions/list-runs.md) | read | Retrieves runs from LOBSTR.IO. |
| [Start Run](actions/start-run.md) | create | Starts a new run in LOBSTR.IO. |

