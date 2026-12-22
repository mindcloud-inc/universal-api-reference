# <img src="https://images.mindcloud.co/apps/icons/images_1773185171372.png" alt="Housecall Pro logo" width="28" height="28"> Housecall Pro: Universal API

Manage customers, jobs, estimates, employees, and schedules

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/housecallPro/latest
- **Category:** Support / Field Service
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.housecallpro.com/
- **Vendor API docs:** https://docs.housecallpro.com/docs/housecall-public-api/a4ca20a18010c-housecall-v1-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/list-customers/run" \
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

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read |  |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Estimate Option Line Items](actions/bulk-update-estimate-option-line-items.md) | update |  |
| [Create Estimate](actions/create-estimate.md) | create |  |
| [Get Estimate](actions/get-estimate.md) | read |  |
| [List Estimates](actions/list-estimates.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [List Job Invoices](actions/list-job-invoices.md) | read |  |
| [Preview Invoice by UUID](actions/preview-invoice-by-uuid.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [Update Job Schedule](actions/update-job-schedule.md) | update |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Lead to Estimate or Job](actions/convert-lead-to-estimate-or-job.md) | create |  |
| [Create Lead](actions/create-lead.md) | create |  |
| [Get Lead](actions/get-lead.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |

### Schedule Window

| Action | Operation | Description |
| --- | --- | --- |
| [Schedule Windows](actions/schedule-windows.md) | read |  |

