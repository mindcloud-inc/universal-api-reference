# <img src="https://images.mindcloud.co/apps/icons/never-bounce_1773414813766.png" alt="NeverBounce logo" width="28" height="28"> NeverBounce: Universal API

Verify email addresses, manage jobs, and download validation results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/neverBounce/latest
- **Category:** Marketing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://neverbounce.com
- **Vendor API docs:** https://developers.neverbounce.com/reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neverBounce/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account details and usage information from NeverBounce. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Verifies an email address in NeverBounce. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job From Remote URL](actions/create-job-from-remote-url.md) | create | Creates a verification job in NeverBounce from a remote CSV URL. |
| [Create Job From Supplied Data](actions/create-job-from-supplied-data.md) | create | Creates a verification job in NeverBounce from supplied rows. |
| [Delete Job](actions/delete-job.md) | delete | Deletes an existing verification job from NeverBounce. |
| [Download Job Results](actions/download-job-results.md) | read | Retrieves downloadable job results from NeverBounce. |
| [Get Job Results](actions/get-job-results.md) | read | Retrieves detailed job results from NeverBounce. |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves the current status of a NeverBounce job. |
| [Parse Job](actions/parse-job.md) | update | Updates an existing NeverBounce job by parsing its uploaded data. |
| [Search Jobs](actions/search-jobs.md) | read | Finds NeverBounce jobs by filter criteria. |
| [Start Job](actions/start-job.md) | update | Updates an existing NeverBounce job by starting verification. |

