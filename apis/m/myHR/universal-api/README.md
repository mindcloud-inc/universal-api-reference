# <img src="https://images.mindcloud.co/apps/icons/id-t0un3aej-logos_1774898499173.jpeg" alt="MyHR logo" width="28" height="28"> MyHR: Universal API

myHR is an HR management platform for employee data, leave, absences, expenses, training, scheduling, and related HR workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/myHR/latest
- **Category:** Human Resources / HRIS
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.myhr.lu/
- **Vendor API docs:** https://www.myhr-api.lu/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employment Statuses](actions/list-employment-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employment-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Assets For Employee](actions/list-employee-assets-for-employee.md) | read |  |

### Bonus

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Bonuses For Employee](actions/list-employee-bonuses-for-employee.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |

### Company Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Assets](actions/list-company-assets.md) | read |  |

### Company Public Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Public Holidays](actions/list-company-public-holidays.md) | read |  |

### Company Time Off Reason

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Time Off Reason](actions/create-company-time-off-reason.md) | create |  |
| [List Company Time Off Reasons](actions/list-company-time-off-reasons.md) | read |  |
| [Update Company Time Off Reason](actions/update-company-time-off-reason.md) | update |  |

### Compensation

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Compensations For Employee](actions/list-employee-compensations-for-employee.md) | read |  |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee](actions/create-employee.md) | create |  |
| [Get Employee By Foreign Key](actions/get-employee-by-foreign-key.md) | read |  |
| [Get Employee By PID](actions/get-employee-by-pid.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |
| [Update Employee](actions/update-employee.md) | update |  |

### Employee Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee Address](actions/create-employee-address.md) | create |  |
| [Get Current Employee Address](actions/get-current-employee-address.md) | read |  |
| [List Employee Addresses](actions/list-employee-addresses.md) | read |  |
| [Update Employee Address](actions/update-employee-address.md) | update |  |

### Employee Skill

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Skills For Employee](actions/list-employee-skills-for-employee.md) | read |  |

### Employee Status

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Employee](actions/activate-employee.md) | update |  |
| [Deactivate Employee](actions/deactivate-employee.md) | update |  |
| [Get Current Employee Status](actions/get-current-employee-status.md) | read |  |
| [List Employee Statuses](actions/list-employee-statuses.md) | read |  |
| [Terminate Employee](actions/terminate-employee.md) | update |  |

### Employment Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Employment Statuses](actions/list-employment-statuses.md) | read |  |

### Expense Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Expense Note](actions/get-employee-expense-note.md) | read |  |
| [List Employee Expense Notes](actions/list-employee-expense-notes.md) | read |  |

### Expense Note Expense

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Note Expenses For Expense Note](actions/list-expense-note-expenses-for-expense-note.md) | read |  |

### Punch Clock Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Punch Clock Balance](actions/get-punch-clock-balance.md) | read |  |

### Punch Clock Clockin

| Action | Operation | Description |
| --- | --- | --- |
| [List Punch Clock Clockins](actions/list-punch-clock-clockins.md) | read |  |

### Time Off Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee Time Off Request](actions/create-employee-time-off-request.md) | create |  |
| [Get Employee Time Off Request](actions/get-employee-time-off-request.md) | read |  |
| [List Employee Time Off Requests](actions/list-employee-time-off-requests.md) | read |  |
| [List Employee Time Off Requests For Employee](actions/list-employee-time-off-requests-for-employee.md) | read |  |
| [Move Employee Time Off Request To Trashbox](actions/move-employee-time-off-request-to-trashbox.md) | delete |  |
| [Update Employee Time Off Request Status](actions/update-employee-time-off-request-status.md) | update |  |

### Time Off Request Day

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Time Off Request Days](actions/list-employee-time-off-request-days.md) | read |  |
| [List Time Off Request Days For Employee](actions/list-time-off-request-days-for-employee.md) | read |  |
| [List Time Off Request Days For Request](actions/list-time-off-request-days-for-request.md) | read |  |

### Time Off Request Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Time Off Request Status](actions/get-employee-time-off-request-status.md) | read |  |

### Training Course

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Training Courses For Employee](actions/list-employee-training-courses-for-employee.md) | read |  |

