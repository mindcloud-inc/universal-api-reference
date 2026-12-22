# <img src="https://images.mindcloud.co/apps/icons/streamtime_1773328903227.png" alt="Streamtime logo" width="28" height="28"> Streamtime: Universal API

Plan jobs, track time, invoice clients, and report profitability

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/streamtime/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.streamtime.net
- **Vendor API docs:** https://api.streamtime.net/v2/swagger

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organisation](actions/get-organisation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/get-organisation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Get Company](actions/get-company.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Contact](actions/create-company-contact.md) | create |  |
| [List Company Contacts](actions/list-company-contacts.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |

### Invoice Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Line Items](actions/list-invoice-line-items.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [Update Job](actions/update-job.md) | update |  |

### Job Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Item](actions/create-job-item.md) | create |  |
| [List Job Items](actions/list-job-items.md) | read |  |

### Job Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Phase](actions/create-job-phase.md) | create |  |
| [List Job Phases](actions/list-job-phases.md) | read |  |

### Job Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Job Status](actions/update-job-status.md) | update |  |

### Logged Time

| Action | Operation | Description |
| --- | --- | --- |
| [Create Logged Time Entry](actions/create-logged-time-entry.md) | create |  |
| [Create Multiple Logged Time Entries](actions/create-multiple-logged-time-entries.md) | create |  |
| [Get Logged Time Entry](actions/get-logged-time-entry.md) | read |  |
| [Update Logged Time Entry](actions/update-logged-time-entry.md) | update |  |

### Organisation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organisation](actions/get-organisation.md) | read |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quote](actions/get-quote.md) | read |  |

### Quote Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Quote Line Items](actions/list-quote-line-items.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Records](actions/search-records.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

