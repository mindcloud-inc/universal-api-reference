# <img src="https://images.mindcloud.co/apps/icons/paycom_1782742380045.png" alt="Paycom logo" width="28" height="28"> Paycom: Universal API

Cloud-based human capital management (HCM) system that provides integrated payroll, human resources (HR), and talent management solutions, allowing businesses to manage their HR and payroll data in one place

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paycom/latest
- **Category:** Human Resources / HRIS
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.paycom.com/
- **Vendor API docs:** https://drive.google.com/drive/folders/1Ug5PtxNyl2okfXJvsiZqWyqhZwS3XkBY?usp=sharing

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Locations](actions/list-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paycom/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (16)

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read |  |
| [List Employee Changed](actions/list-employee.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |
| [List Employees Active](actions/list-employees-active.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Custom Fields](actions/get-employee-custom-fields.md) | read |  |
| [Get Employee Effective Rate](actions/get-employee-effective-rate.md) | read |  |
| [Get Employee New Hire](actions/get-employee-new-hire.md) | read |  |
| [Get Employee Rate](actions/get-employee-rate.md) | read |  |
| [Get Employee Sensitive](actions/get-employee-sensitive.md) | read |  |
| [List Employee Changes](actions/list-employee-changes.md) | read |  |
| [List Employee ids](actions/list-employees-ids.md) | read |  |
| [List Employees Sensitive Changes](actions/list-employees-sensitive-changes.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Clocked In/Out Status](actions/get-clocked-in-out-status.md) | read |  |
| [Get Punch Audit](actions/get-punch-audit.md) | read | The Get method returns historical information for an employee's punches in a given date range. This method defaults to the current pay… |
| [Get Punch History](actions/get-punch-history.md) | read |  |

