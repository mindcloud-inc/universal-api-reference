# <img src="https://images.mindcloud.co/apps/icons/alliance-hcm_1792020310025.png" alt="Alliance HCM logo" width="28" height="28"> Alliance HCM: Universal API

Alliance HCM: Read employees, employee changes, and pay rates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/allianceHCM/latest
- **Category:** Human Resources / HRIS
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://alliancehcm.com/
- **Vendor API docs:** https://api2.hralliance.net/JSONAPIManual.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Database Time](actions/get-database-time.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allianceHCM/actions/get-database-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Time](actions/get-database-time.md) | read |  |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read |  |
| [Get Employee Employment Details](actions/get-employee-employment-details.md) | read |  |
| [List Employee Employment Type Changes](actions/list-employee-employment-type-changes.md) | read |  |
| [List Employee Status Changes](actions/list-employee-status-changes.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |

### Employee Change

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Change Log Sync Time](actions/get-employee-change-checkpoint.md) | read |  |
| [List Employee Changes](actions/list-employee-changes.md) | read |  |

### Employee Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Job Changes](actions/list-employee-job-changes.md) | read |  |

### Employee Pay Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pay Rate Change Checkpoint](actions/get-pay-rate-change-checkpoint.md) | read |  |
| [List Employee Pay Rate Changes](actions/list-employee-pay-rate-changes.md) | read |  |
| [List Employee Pay Rates](actions/list-employee-pay-rates.md) | read |  |

### Employee Paycheck

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Pay History](actions/list-employee-pay-history.md) | read |  |
| [List Employee Paycheck Line Items](actions/list-employee-paycheck-line-items.md) | read |  |

