# <img src="https://images.mindcloud.co/apps/icons/favicon-apidocs-jobsoid-com-48x48_1776802815822.png" alt="Jobsoid logo" width="28" height="28"> Jobsoid: Universal API

Source candidates, manage hiring pipelines, and publish jobs with Jobsoid

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jobsoid/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.jobsoid.com/
- **Vendor API docs:** https://apidocs.jobsoid.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get job](actions/get-job.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobsoid/actions/get-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "130458"
  }
}'
```

## Actions (6)

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [List departments](actions/list-departments.md) | read | Retrieves departments from Jobsoid. |

### Divisions

| Action | Operation | Description |
| --- | --- | --- |
| [List divisions](actions/list-divisions.md) | read | Retrieves divisions from Jobsoid. |

### Job Postings

| Action | Operation | Description |
| --- | --- | --- |
| [Get job](actions/get-job.md) | read | Retrieves a published job from Jobsoid. |
| [List jobs](actions/list-jobs.md) | read | Retrieves published jobs from Jobsoid. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List locations](actions/list-locations.md) | read | Retrieves locations from Jobsoid. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List job functions](actions/list-job-functions.md) | read | Retrieves job functions from Jobsoid. |

