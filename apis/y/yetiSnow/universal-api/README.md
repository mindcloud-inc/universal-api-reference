# <img src="https://images.mindcloud.co/apps/icons/yeti-snow_1775164871428.png" alt="Yeti Snow logo" width="28" height="28"> Yeti Snow: Universal API

Field service software for snow removal and lawn care operations, including dispatch, scheduling, crew tracking, quoting, route optimization, site photos, and time tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yetiSnow/latest
- **Category:** Support / Field Service
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.yetisnow.com
- **Vendor API docs:** https://documenter.getpostman.com/view/5759255/Uyxohiig

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site History](actions/get-site-history.md) | read |  |
| [List Site History](actions/list-site-history.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Contractor Users](actions/list-contractor-users.md) | read |  |
| [List Sub-contractor Users](actions/list-sub-contractor-users.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Image](actions/get-site-image.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Record](actions/get-billing-record.md) | read |  |
| [Get Sub-contractor Billing](actions/get-sub-contractor-billing.md) | read |  |
| [List Billings](actions/list-billings.md) | read |  |
| [List Sub-contractor Billings](actions/list-sub-contractor-billings.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Contractor Sites](actions/list-contractor-sites.md) | read |  |
| [List Sub-contractor Sites](actions/list-sub-contractor-sites.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Route](actions/get-route.md) | read |  |
| [List Routes](actions/list-routes.md) | read |  |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read |  |
| [List Services](actions/list-services.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read |  |
| [Get Site Dataprovider](actions/get-site-dataprovider.md) | read |  |
| [List Sites](actions/list-sites.md) | read |  |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Timesheet](actions/get-employee-timesheet.md) | read |  |
| [List Employee Timesheets](actions/list-employee-timesheets.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [Get User Filter Dataprovider](actions/get-user-filter-dataprovider.md) | read |  |
| [Get User Store Dataprovider](actions/get-user-store-dataprovider.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contractor](actions/get-contractor.md) | read |  |
| [Get Sub-contractor](actions/get-sub-contractor.md) | read |  |
| [List Contractors](actions/list-contractors.md) | read |  |
| [List Sub-contractors](actions/list-sub-contractors.md) | read |  |
| [Search Contractor Companies](actions/search-contractor-companies.md) | read |  |
| [Search Sub-contractor Companies](actions/search-sub-contractor-companies.md) | read |  |

