# <img src="https://images.mindcloud.co/apps/icons/zenoti-icon_1782394814458.png" alt="Zenoti logo" width="28" height="28"> Zenoti: Universal API

The AI First platform that helps your business grow

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zenoti/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zenoti.com/
- **Vendor API docs:** https://docs.zenoti.com/reference/generate-an-access-token

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Centers](actions/list-centers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-centers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (18)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [List Appointments](actions/list-appointments.md) | read |  |
| [List Appointments By Guest](actions/list-appointments-by-guest.md) | read |  |
| [Get Appointments Report](actions/list-appointments-flat-file.md) | read | Returns a simpler result than List Appointments |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guest Details](actions/get-guest-details.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read |  |
| [List Therapists](actions/list-therapists.md) | read |  |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [List Center Membership Details](actions/list-center-membership-details.md) | read |  |
| [List Guest Memberships](actions/list-guest-memberships.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Centers](actions/list-centers.md) | read | This API retrieves an organization's list of active centers. |
| [Get Memberships Report](actions/list-memberships.md) | read |  |
| [List Services](actions/list-services.md) | read |  |

### Package Benefit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package Benefits Detail Report](actions/get-package-benefits-detail-report.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collections Report](actions/list-collections.md) | read |  |
| [Get Sales Report](actions/list-sales.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchases By Guest](actions/list-purchases-by-guest.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Accrual Report](actions/get-sales-accrual-report.md) | read |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Center Blockout Times](actions/list-center-blockout-times.md) | read |  |
| [List Center Employee Schedules](actions/list-center-employee-schedules.md) | read |  |

