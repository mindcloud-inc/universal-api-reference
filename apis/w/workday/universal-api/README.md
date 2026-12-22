# <img src="https://images.mindcloud.co/apps/icons/favicon-www-workday-com-48x48_1782311713391.png" alt="Workday logo" width="28" height="28"> Workday: Universal API

Workday scaffold based on the attached Time Tracking v5 OpenAPI spec. Current scope covers worker retrieval plus worker time block retrieval and create/update shells for timesheet-style entries.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/workday/latest
- **Category:** Human Resources / HRIS
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.workday.com
- **Vendor API docs:** https://community.workday.com/sites/default/files/file-hosting/restapi/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workers](actions/get-workers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workday/actions/get-workers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (12)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token](actions/get-token.md) | read | Exchange a refresh token for a new Workday access token. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Profiles](actions/get-job-profiles.md) | read |  |
| [Get Person](actions/get-person.md) | read | Get a single person from the Workday Person API by Workday person ID. |
| [Get Worker](actions/get-worker.md) | read | Get a single worker from Workday Time Tracking by Workday worker ID. |
| [Get Workers](actions/get-workers.md) | read | List workers from Workday Time Tracking with optional name or worker ID search, visibility filtering, and pagination. |
| [Get Workers History](actions/get-workers-history.md) | read |  |
| [List People](actions/list-people.md) | read | List people from the Workday Person API, optionally filtering by universal ID. |
| [List Time Tracking Workers](actions/list-time-tracking-workers.md) | read | List workers from Workday Time Tracking with optional search, organization visibility filtering, and pagination. |
| [List Worker Organizations](actions/list-worker-organizations.md) | read |  |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timesheet Entry](actions/create-timesheet-entry.md) | create | Create a worker time block in Workday Time Tracking for a specific worker using either quantity-based or clock-in and clock-out entry… |
| [List Worker Time Blocks](actions/list-worker-time-blocks.md) | read | List worker time blocks from Workday Time Tracking so you can review timesheet-style entries by worker, date range, status, project, or… |
| [Update Timesheet Entry](actions/update-timesheet-entry.md) | update | Update an existing worker time block in Workday Time Tracking for a specific worker and time block ID. |

