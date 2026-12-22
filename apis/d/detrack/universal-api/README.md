# <img src="https://images.mindcloud.co/apps/icons/idue-fc-4cc-1774284757231_1774284765081.jpeg" alt="Detrack logo" width="28" height="28"> Detrack: Universal API

Manage delivery jobs, routes, depots, tracking, and proof of delivery

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/detrack/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.detrack.com
- **Vendor API docs:** https://detrackapiv2.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Depots](actions/list-depots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/detrack/actions/list-depots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Depot

| Action | Operation | Description |
| --- | --- | --- |
| [List Depots](actions/list-depots.md) | read | Retrieves a list of depots from Detrack. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Create Jobs](actions/batch-create-jobs.md) | create | Creates multiple jobs in Detrack at once. |
| [Batch Delete Jobs](actions/batch-delete-jobs.md) | delete | Deletes multiple jobs from Detrack at once. |
| [Batch Update Jobs](actions/batch-update-jobs.md) | update | Updates multiple jobs in Detrack at once. |
| [Create Job](actions/create-job.md) | create | Creates a new job in Detrack. |
| [Reattempt Job](actions/reattempt-job.md) | update | Reattempts a failed job in Detrack. |

### Job Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Job By D.O. Number](actions/export-job-by-do-number.md) | read | Exports a job document from Detrack by D.O. number. |
| [Export Job By D.O. Number And Date](actions/export-job-by-do-number-and-date.md) | read | Exports a job document from Detrack by D.O. number and date. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Depots](actions/bulk-create-depots.md) | create | Creates multiple depots in Detrack at once. |
| [Bulk Delete Depots](actions/bulk-delete-depots.md) | delete | Deletes multiple depots from Detrack at once. |
| [Bulk Update Depots](actions/bulk-update-depots.md) | update | Updates multiple depots in Detrack at once. |
| [Create Depot](actions/create-depot.md) | create | Creates a new depot in Detrack. |
| [Delete Job By D.O. Number](actions/delete-job-by-do-number.md) | delete | Deletes an existing job from Detrack by D.O. number. |
| [Delete Job By D.O. Number And Date](actions/delete-job-by-do-number-and-date.md) | delete | Deletes an existing job from Detrack by D.O. number and date. |
| [List Depots By Name](actions/list-depots-by-name.md) | read | Finds depots in Detrack by depot name. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from Detrack with optional filters. |
| [Retrieve Job By D.O. Number](actions/retrieve-job-by-do-number.md) | read | Retrieves a job from Detrack by D.O. number. |
| [Retrieve Job By D.O. Number And Date](actions/retrieve-job-by-do-number-and-date.md) | read | Retrieves a job from Detrack by D.O. number and date. |
| [Search Jobs](actions/search-jobs.md) | read | Finds jobs in Detrack by search criteria. |
| [Update Job By D.O. Number](actions/update-job-by-do-number.md) | update | Updates an existing job in Detrack by D.O. number. |
| [Update Job By D.O. Number And Date](actions/update-job-by-do-number-and-date.md) | update | Updates an existing job in Detrack by D.O. number and date. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Routes By Date](actions/list-routes-by-date.md) | read | Retrieves routes from Detrack for a specific date. |
| [List Routes By Name](actions/list-routes-by-name.md) | read | Finds routes in Detrack by route name and date. |

