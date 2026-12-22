# <img src="https://images.mindcloud.co/apps/icons/hr-icon_1774644372277.jpeg" alt="TalentHR logo" width="28" height="28"> TalentHR: Universal API

Manage employee records, directory, ATS applicants, time off, benefits, documents, tasks, and assets in TalentHR.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/talentHR/latest
- **Category:** Human Resources / HRIS
- **Actions:** 52
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.talenthr.io/
- **Vendor API docs:** https://apidocs.talenthr.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Directory](actions/get-directory.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-directory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (52)

### Applicant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Applicant](actions/get-applicant.md) | read | Retrieves an applicant from TalentHR. |

### Benefit

| Action | Operation | Description |
| --- | --- | --- |
| [List Benefits](actions/list-benefits.md) | read | Retrieves benefits from TalentHR. |

### Benefit Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Benefit Category](actions/create-benefit-category.md) | create | Creates a new benefit category in TalentHR. |
| [List Benefit Categories](actions/list-benefit-categories.md) | read | Retrieves benefit categories from TalentHR. |
| [Update Benefit Category](actions/update-benefit-category.md) | update | Updates an existing benefit category in TalentHR. |

### Benefit Filters

| Action | Operation | Description |
| --- | --- | --- |
| [Get Benefit Filters](actions/get-benefit-filters.md) | read | Retrieves benefit filters from TalentHR. |

### Blocked Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Off Blocked Periods](actions/list-time-off-blocked-periods.md) | read | Retrieves blocked time off periods from TalentHR. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [List Candidates](actions/list-candidates.md) | read | Retrieves candidates from TalentHR. |

### Company Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Documents](actions/list-company-documents.md) | read | Retrieves company documents from TalentHR. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves supported countries from TalentHR. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read | Retrieves departments from TalentHR. |

### Directory Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Directory Filters](actions/get-directory-filters.md) | read | Retrieves employee directory filters from TalentHR. |

### Division

| Action | Operation | Description |
| --- | --- | --- |
| [Create Division](actions/create-division.md) | create | Creates a new division in TalentHR. |
| [List Divisions](actions/list-divisions.md) | read | Retrieves divisions from TalentHR. |
| [Update Division](actions/update-division.md) | update | Updates an existing division in TalentHR. |

### Education Level

| Action | Operation | Description |
| --- | --- | --- |
| [List Education Levels](actions/list-education-levels.md) | read | Retrieves education levels from TalentHR. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Directory](actions/get-directory.md) | read | Retrieves the employee directory from TalentHR. |
| [Get Employee](actions/get-employee.md) | read | Retrieves an employee from TalentHR. |
| [Get Employee Job Info](actions/get-employee-job-info.md) | read | Retrieves employee job details from TalentHR. |
| [List Employee Managers](actions/list-employee-managers.md) | read | Retrieves an employee's managers from TalentHR. |

### Employee Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Assets](actions/list-employee-assets.md) | read | Retrieves an employee's assets from TalentHR. |

### Employee Available Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Available Assets](actions/list-employee-available-assets.md) | read | Retrieves an employee's available assets from TalentHR. |

### Employee Benefit

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Benefits](actions/list-employee-benefits.md) | read | Retrieves an employee's benefits from TalentHR. |

### Employee Completed Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Completed Tasks](actions/list-employee-completed-tasks.md) | read | Retrieves an employee's completed tasks from TalentHR. |

### Employee Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Custom Fields](actions/list-employee-custom-fields.md) | read | Retrieves an employee's custom fields from TalentHR. |

### Employee Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Documents](actions/list-employee-documents.md) | read | Retrieves an employee's documents from TalentHR. |

### Employee Pending Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Pending Tasks](actions/list-employee-pending-tasks.md) | read | Retrieves an employee's pending tasks from TalentHR. |

### Employee Time Off Budget

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Time Off Budgets](actions/list-employee-time-off-budgets.md) | read | Retrieves an employee's time off budgets from TalentHR. |

### Employee Time Off Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Time Off Requests](actions/list-employee-time-off-requests.md) | read | Retrieves an employee's time off requests from TalentHR. |

### Employment Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Employment Statuses](actions/list-employment-statuses.md) | read | Retrieves employment statuses from TalentHR. |

### Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [Create Holiday](actions/create-holiday.md) | create | Creates a new holiday in TalentHR. |
| [List Holidays](actions/list-holidays.md) | read | Retrieves holidays from TalentHR. |
| [Update Holiday](actions/update-holiday.md) | update | Updates an existing holiday in TalentHR. |

### Holiday Year

| Action | Operation | Description |
| --- | --- | --- |
| [List Holiday Years](actions/list-holiday-years.md) | read | Retrieves holiday years from TalentHR. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Title](actions/create-job-title.md) | create | Creates a new job title in TalentHR. |
| [Update Job Title](actions/update-job-title.md) | update | Updates an existing job title in TalentHR. |

### Job Position

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Positions](actions/list-job-positions.md) | read | Retrieves job positions from TalentHR. |

### Job Position Applicant

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Position Applicants](actions/list-job-position-applicants.md) | read | Retrieves applicants for a TalentHR job position. |

### Job Title

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Titles](actions/list-job-titles.md) | read | Retrieves job titles from TalentHR. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves supported languages from TalentHR. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from TalentHR. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in TalentHR. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in TalentHR. |

### Nationality

| Action | Operation | Description |
| --- | --- | --- |
| [List Nationalities](actions/list-nationalities.md) | read | Retrieves supported nationalities from TalentHR. |

### Organization Chart Node

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Chart](actions/get-organization-chart.md) | read | Retrieves the organization chart from TalentHR. |

### Published Job Position

| Action | Operation | Description |
| --- | --- | --- |
| [List Published Job Positions](actions/list-published-job-positions.md) | read | Retrieves published job positions from TalentHR. |

### Relationship Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Relationship Types](actions/list-relationship-types.md) | read | Retrieves relationship types from TalentHR. |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Off Blocked Period](actions/create-time-off-blocked-period.md) | create | Creates a new blocked time off period in TalentHR. |
| [Create Time Off Type](actions/create-time-off-type.md) | create | Creates a new time off type in TalentHR. |
| [Update Time Off Blocked Period](actions/update-time-off-blocked-period.md) | update | Updates an existing blocked time off period in TalentHR. |

### Time Off Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Off Types](actions/list-time-off-types.md) | read | Retrieves time off types from TalentHR. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [List Timezones](actions/list-timezones.md) | read | Retrieves supported timezones from TalentHR. |

