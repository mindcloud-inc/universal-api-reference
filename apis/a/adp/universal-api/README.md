# <img src="https://images.mindcloud.co/apps/icons/image-2848-vectorized_1782233120520.png" alt="ADP logo" width="28" height="28"> ADP: Universal API

Experience better HR and payroll

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/adp/latest
- **Category:** Human Resources / HRIS
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.adp.com/
- **Vendor API docs:** https://developers.adp.com/build/api-explorer

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Business Units](actions/list-business-units.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-business-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Worker](actions/get-worker.md) | read |  |
| [List Workers](actions/get-workers.md) | read | Request the list of all available workers. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Associate Work Locations](actions/list-associate-work-locations.md) | read | Associate Work Locations |
| [List Business Units](actions/list-business-units.md) | read | Associate Business Units |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Pay Data Input](actions/list-pay-data-input.md) | read |  |

### Pay Statement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Worker Pay Statement](actions/list-worker-pay-statement-by-uri.md) | read |  |
| [List Worker Pay Statements](actions/list-worker-pay-statements.md) | read |  |

### Payroll Allocation Earning

| Action | Operation | Description |
| --- | --- | --- |
| [List Payroll Allocation Earnings](actions/list-payroll-allocation-earnings.md) | read |  |

### Payroll Group Pay Period

| Action | Operation | Description |
| --- | --- | --- |
| [List Payroll Groups](actions/list-payroll-groups.md) | read |  |

### Payroll Group Pay Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payroll Group Pay Schedule](actions/get-payroll-group-pay-schedule.md) | read |  |

### Payroll Output

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payroll Earning Allocations](actions/get-payroll-earning-allocations.md) | read |  |
| [Get Payroll Output](actions/get-payroll-output.md) | read |  |
| [List Payroll Outputs](actions/list-payroll-outputs.md) | read |  |

### Payroll Summary Earning

| Action | Operation | Description |
| --- | --- | --- |
| [List Payroll Summary Earnings](actions/list-payroll-summary-earnings.md) | read |  |

### Payrolls

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payroll Batch](actions/create-payroll-batch.md) | create |  |
| [Get Payroll Metadata](actions/get-payroll-meta-data.md) | read |  |

### Time Off Balance

| Action | Operation | Description |
| --- | --- | --- |
| [List Worker Time Off Balances](actions/list-worker-time-off-balances.md) | read |  |

### Time Off Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Worker Time Off Requests](actions/list-worker-time-off-requests.md) | read |  |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Card](actions/create-time-card.md) | create |  |
| [List Time Cards by Associate ID](actions/list-time-cards-by-associate-id.md) | read | Getting all presence time entries for an employee and for a given period. |

### Worker Additional Remuneration

| Action | Operation | Description |
| --- | --- | --- |
| [List Worker Additional Remunerations](actions/list-worker-additional-remunerations.md) | read |  |

### Worker Leave

| Action | Operation | Description |
| --- | --- | --- |
| [List Worker Leaves](actions/list-worker-leaves.md) | read |  |

### Worker Payroll Instruction

| Action | Operation | Description |
| --- | --- | --- |
| [List Worker Payroll Instructions](actions/list-worker-payroll-instructions.md) | read |  |

### Worker Reportable Benefits Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Worker Reportable Benefits Metadata](actions/get-worker-reportable-benefits-meta.md) | read |  |

