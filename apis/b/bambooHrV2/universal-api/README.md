# <img src="https://images.mindcloud.co/apps/icons/bamboo-hr_1773069235672.png" alt="BambooHR logo" width="28" height="28"> BambooHR: Universal API

Manage employee records, time off, benefits, and directory data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bambooHrV2/latest
- **Category:** Human Resources / HRIS
- **Actions:** 184
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bamboohr.com
- **Vendor API docs:** https://documentation.bamboohr.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employees](actions/list-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bambooHrV2/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (184)

### Account Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Properties](actions/get-company-properties.md) | read | Retrieves company properties from BambooHR. |
| [Get Country by ID](actions/get-country-by-id.md) | read | Retrieves country by id from BambooHR. |
| [Get Currency Conversion Rates](actions/get-currency-conversion-rates.md) | read | Retrieves currency conversion rates from BambooHR. |
| [Get Timezone by ID](actions/get-timezone-by-id.md) | read | Retrieves timezone by id from BambooHR. |
| [Get Timezone by ZIP Code](actions/get-timezone-by-zip-code.md) | read | Retrieves timezone by zip code from BambooHR. |
| [List Bank Holidays](actions/list-bank-holidays.md) | read | Lists bank holidays from BambooHR. |
| [List Countries](actions/list-countries.md) | read | Lists countries from BambooHR. |
| [List Country Provinces](actions/list-country-provinces.md) | read | Lists country provinces from BambooHR. |
| [List Currency Types](actions/list-currency-types.md) | read | Lists currency types from BambooHR. |
| [List Industries](actions/list-industries.md) | read | Lists industries from BambooHR. |
| [List Provinces](actions/list-provinces.md) | read | Lists provinces from BambooHR. |
| [List Timezones](actions/list-timezones.md) | read | Lists timezones from BambooHR. |

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Configuration](actions/get-alert-configuration.md) | read | Retrieves alert configuration from BambooHR. |
| [List Alert Configurations](actions/list-alert-configurations.md) | read | Lists alert configurations from BambooHR. |
| [List Alert Templates](actions/list-alert-templates.md) | read | Lists alert templates from BambooHR. |

### Applicant Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Application Details](actions/get-job-application-details.md) | read | Retrieves job application details from BambooHR. |
| [List Applicant Statuses](actions/list-applicant-statuses.md) | read | Lists applicant statuses from BambooHR. |
| [List Hiring Leads](actions/list-hiring-leads.md) | read | Lists hiring leads from BambooHR. |
| [List Hiring Locations](actions/list-hiring-locations.md) | read | Lists hiring locations from BambooHR. |
| [List Job Applications](actions/list-job-applications.md) | read | Lists job applications from BambooHR. |
| [List Job Summaries](actions/list-job-summaries.md) | read | Lists job summaries from BambooHR. |

### Benefits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Benefits](actions/get-employee-benefits.md) | read | Retrieves employee benefit enrollments from BambooHR. |
| [Get Member Benefit Events](actions/get-member-benefit-events.md) | read | Retrieves member benefit events from BambooHR. |
| [Get Member Benefits](actions/get-member-benefits.md) | read | Retrieves member benefit enrollments from BambooHR. |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Events](actions/list-calendar-events.md) | read | Lists calendar events from BambooHR. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Benefit Coverages](actions/get-benefit-coverages.md) | read | Retrieves benefit coverage options from BambooHR. |
| [Get Benefit Deduction Types](actions/get-benefit-deduction-types.md) | read | Retrieves benefit deduction types from BambooHR. |
| [Get Time Off Types](actions/get-time-off-types.md) | read | Retrieves time off types from BambooHR. |

### Change Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Changed Employee I Ds](actions/get-changed-employee-i-ds.md) | read | Retrieves changed employee i ds from BambooHR. |
| [Get Changed Employee Table Data](actions/get-changed-employee-table-data.md) | read | Retrieves changed employee table data from BambooHR. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Information](actions/get-company-information.md) | read | Retrieves company profile information from BambooHR. |

### Company Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company File](actions/get-company-file.md) | read | Retrieves company file from BambooHR. |
| [List Company Files and Categories](actions/list-company-files-and-categories.md) | read | Lists company files and categories from BambooHR. |

### Company Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Profile Integrations](actions/get-company-profile-integrations.md) | read | Retrieves company profile integrations from BambooHR. |

### Compensation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Equity Settings](actions/get-company-equity-settings.md) | read | Retrieves company equity settings from BambooHR. |
| [List Available Compensation Tools](actions/list-available-compensation-tools.md) | read | Lists available compensation tools from BambooHR. |

### Compensation Benchmarking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Compensation Benchmark Details](actions/get-compensation-benchmark-details.md) | read | Retrieves compensation benchmark details from BambooHR. |
| [Get Compensation Benchmark Export](actions/get-compensation-benchmark-export.md) | read | Retrieves compensation benchmark export from BambooHR. |
| [List Compensation Benchmark Sources](actions/list-compensation-benchmark-sources.md) | read | Lists compensation benchmark sources from BambooHR. |
| [List Compensation Benchmarks](actions/list-compensation-benchmarks.md) | read | Lists compensation benchmarks from BambooHR. |

### Compensation Planning

| Action | Operation | Description |
| --- | --- | --- |
| [Get Change Communication Letter Details](actions/get-change-communication-letter-details.md) | read | Retrieves change communication letter details from BambooHR. |
| [Get Compensation Planning Approval Flows](actions/get-compensation-planning-approval-flows.md) | read | Retrieves compensation planning approval flows from BambooHR. |
| [Get Compensation Planning Cycle Budgets](actions/get-compensation-planning-cycle-budgets.md) | read | Retrieves compensation planning cycle budgets from BambooHR. |
| [Get Compensation Planning Cycle Details](actions/get-compensation-planning-cycle-details.md) | read | Retrieves compensation planning cycle details from BambooHR. |
| [Get Compensation Planning Cycle Summary](actions/get-compensation-planning-cycle-summary.md) | read | Retrieves compensation planning cycle summary from BambooHR. |
| [Get Compensation Planning Cycle Worksheet](actions/get-compensation-planning-cycle-worksheet.md) | read | Retrieves compensation planning cycle worksheet from BambooHR. |
| [Get Compensation Planning Worksheet CSV](actions/get-compensation-planning-worksheet-csv.md) | read | Retrieves compensation planning worksheet csv from BambooHR. |
| [List Compensation Planning Cycle Admins](actions/list-compensation-planning-cycle-admins.md) | read | Lists compensation planning cycle admins from BambooHR. |
| [List Compensation Planning Cycles](actions/list-compensation-planning-cycles.md) | read | Lists compensation planning cycles from BambooHR. |
| [List Employees in Compensation Planning Cycle](actions/list-employees-in-compensation-planning-cycle.md) | read | Lists employees in compensation planning cycle from BambooHR. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves custom field from BambooHR. |
| [List Archived Custom Fields](actions/list-archived-custom-fields.md) | read | Lists archived custom fields from BambooHR. |
| [List Custom Field List Values](actions/list-custom-field-list-values.md) | read | Lists custom field list values from BambooHR. |
| [List Custom Field Types](actions/list-custom-field-types.md) | read | Lists custom field types from BambooHR. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Lists custom fields from BambooHR. |

### Custom Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Legacy Report Field Map](actions/get-legacy-report-field-map.md) | read | Retrieves legacy report field map from BambooHR. |
| [Get Legacy Report ID Map](actions/get-legacy-report-id-map.md) | read | Retrieves legacy report id map from BambooHR. |

### Custom Tables

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Table](actions/get-custom-table.md) | read | Retrieves custom table from BambooHR. |
| [List Custom Tables](actions/list-custom-tables.md) | read | Lists custom tables from BambooHR. |

### Dataset Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fields from Dataset](actions/get-fields-from-dataset.md) | read | Retrieves fields for a dataset from BambooHR. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Datasets](actions/get-datasets.md) | read | Retrieves a list of datasets from BambooHR. |
| [Get Fields from Dataset V1 2](actions/get-fields-from-dataset-v12.md) | read | Retrieves fields from dataset v1 2 from BambooHR. |
| [List Datasets V1 2](actions/list-datasets-v12.md) | read | Lists datasets v1 2 from BambooHR. |

### Dependents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Dependent](actions/get-employee-dependent.md) | read | Retrieves one employee dependent from BambooHR. |
| [Get Employee Dependents](actions/get-employee-dependents.md) | read | Retrieves employee dependent records from BambooHR. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee](actions/create-employee.md) | create | Creates a new employee in BambooHR. |
| [Get Changed Employees](actions/get-changed-employees.md) | read | Retrieves changed employee IDs from BambooHR. |
| [Get Employee](actions/get-employee.md) | read | Retrieves details for one employee from BambooHR. |
| [List Employees](actions/list-employees.md) | read | Retrieves a list of employees from BambooHR. |
| [Update Employee](actions/update-employee.md) | update | Updates an existing employee in BambooHR. |

### Employee Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee File](actions/get-employee-file.md) | read | Retrieves employee file from BambooHR. |
| [List Employee Files](actions/list-employee-files.md) | read | Lists employee files from BambooHR. |

### Employee Tables

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Table Rows](actions/list-employee-table-rows.md) | read | Lists employee table rows from BambooHR. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Directory](actions/get-employee-directory.md) | read | Retrieves the published employee directory from BambooHR. |

### Employeeverification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Verification Integration Status](actions/get-employee-verification-integration-status.md) | read | Retrieves employee verification integration status from BambooHR. |
| [List Employee Verification Records for an Employee](actions/list-employee-verification-records-for-an-employee.md) | read | Lists employee verification records for an employee from BambooHR. |

### Employer Benefits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Benefits](actions/get-company-benefits.md) | read | Retrieves company benefit plans from BambooHR. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fields](actions/get-fields.md) | read | Retrieves available field metadata from BambooHR. |

### Goals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alignable Goal Options](actions/get-alignable-goal-options.md) | read | Retrieves alignable goal options from BambooHR. |
| [Get Goal Aggregate](actions/get-goal-aggregate.md) | read | Retrieves goal aggregate from BambooHR. |
| [Get Goal Creation Permission](actions/get-goal-creation-permission.md) | read | Retrieves goal creation permission from BambooHR. |
| [Get Goal Filters V1 2](actions/get-goal-filters-v12.md) | read | Retrieves goal filters v1 2 from BambooHR. |
| [Get Goals Aggregate V1 2](actions/get-goals-aggregate-v12.md) | read | Retrieves goals aggregate v1 2 from BambooHR. |
| [List Goal Comments](actions/list-goal-comments.md) | read | Lists goal comments from BambooHR. |
| [List Goal Sharing Options](actions/list-goal-sharing-options.md) | read | Lists goal sharing options from BambooHR. |
| [List Goals](actions/list-goals.md) | read | Lists goals from BambooHR. |

### Holidays

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Holiday](actions/get-catalog-holiday.md) | read | Retrieves catalog holiday from BambooHR. |
| [Get Company Holiday](actions/get-company-holiday.md) | read | Retrieves company holiday from BambooHR. |
| [List Catalog Holidays](actions/list-catalog-holidays.md) | read | Lists catalog holidays from BambooHR. |
| [List Company Holidays](actions/list-company-holidays.md) | read | Lists company holidays from BambooHR. |

### Hours

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Tracking Record](actions/get-time-tracking-record.md) | read | Retrieves time tracking record from BambooHR. |

### List Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get List Field Details](actions/get-list-field-details.md) | read | Retrieves list field details from BambooHR. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Location](actions/get-job-location.md) | read | Retrieves job location from BambooHR. |
| [List Job Locations](actions/list-job-locations.md) | read | Lists job locations from BambooHR. |

### Onboarding

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Onboarding Experience by ID](actions/get-employee-onboarding-experience-by-id.md) | read | Retrieves employee onboarding experience by id from BambooHR. |
| [Get New Hire Packet by ID](actions/get-new-hire-packet-by-id.md) | read | Retrieves new hire packet by id from BambooHR. |
| [Get Welcome New Hires Widget](actions/get-welcome-new-hires-widget.md) | read | Retrieves welcome new hires widget from BambooHR. |
| [List Employee Onboarding Experiences](actions/list-employee-onboarding-experiences.md) | read | Lists employee onboarding experiences from BambooHR. |
| [List New Hire Packets](actions/list-new-hire-packets.md) | read | Lists new hire packets from BambooHR. |

### Pay Grades & Bands

| Action | Operation | Description |
| --- | --- | --- |
| [Get Compensation Level Group Status Counts](actions/get-compensation-level-group-status-counts.md) | read | Retrieves compensation level group status counts from BambooHR. |
| [Get Job Titles and Level Assignments](actions/get-job-titles-and-level-assignments.md) | read | Retrieves job titles and level assignments from BambooHR. |
| [Get Levels and Bands Review](actions/get-levels-and-bands-review.md) | read | Retrieves levels and bands review from BambooHR. |
| [Get Levels and Bands Status](actions/get-levels-and-bands-status.md) | read | Retrieves levels and bands status from BambooHR. |
| [Get Pay Bands](actions/get-pay-bands.md) | read | Retrieves pay bands from BambooHR. |
| [Get Published Levels and Bands](actions/get-published-levels-and-bands.md) | read | Retrieves published levels and bands from BambooHR. |
| [List Compensation Level Groups and Levels](actions/list-compensation-level-groups-and-levels.md) | read | Lists compensation level groups and levels from BambooHR. |
| [List Job Titles with Employees](actions/list-job-titles-with-employees.md) | read | Lists job titles with employees from BambooHR. |

### Photos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Photo](actions/get-employee-photo.md) | read | Retrieves employee photo from BambooHR. |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Off Policies](actions/get-time-off-policies.md) | read | Retrieves time off policies from BambooHR. |
| [Get Time Off Policies for Employee](actions/get-time-off-policies-for-employee.md) | read | Retrieves time off policies for an employee from BambooHR. |

### Recognition Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Celebration Template Image Download URL](actions/get-celebration-template-image-download-url.md) | read | Retrieves celebration template image download url from BambooHR. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report by ID](actions/get-report-by-id.md) | read | Retrieves a custom report from BambooHR by ID. |
| [Get Reports](actions/get-reports.md) | read | Retrieves available custom reports from BambooHR. |

### Scheduling

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves schedule from BambooHR. |
| [Get Schedule PDF](actions/get-schedule-pdf.md) | read | Retrieves schedule pdf from BambooHR. |
| [Get Shift](actions/get-shift.md) | read | Retrieves shift from BambooHR. |
| [List Open Shifts](actions/list-open-shifts.md) | read | Lists open shifts from BambooHR. |
| [List Schedules](actions/list-schedules.md) | read | Lists schedules from BambooHR. |
| [List Scheduling Timezones](actions/list-scheduling-timezones.md) | read | Lists scheduling timezones from BambooHR. |
| [List Shift Assessments](actions/list-shift-assessments.md) | read | Lists shift assessments from BambooHR. |
| [List Shift Claims](actions/list-shift-claims.md) | read | Lists shift claims from BambooHR. |
| [List Shifts](actions/list-shifts.md) | read | Lists shifts from BambooHR. |

### Table Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tabular Fields](actions/get-tabular-fields.md) | read | Retrieves available tabular field metadata from BambooHR. |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Off Category](actions/get-time-off-category.md) | read | Retrieves time off category from BambooHR. |
| [Get Time Off Policy](actions/get-time-off-policy.md) | read | Retrieves time off policy from BambooHR. |
| [Get Time Off Request](actions/get-time-off-request.md) | read | Retrieves time off request from BambooHR. |
| [List Absent Employees](actions/list-absent-employees.md) | read | Lists absent employees from BambooHR. |
| [List Employee Time Off Policies](actions/list-employee-time-off-policies.md) | read | Lists employee time off policies from BambooHR. |
| [List Employee Time Off Policies V1 1](actions/list-employee-time-off-policies-v11.md) | read | Lists employee time off policies v1 1 from BambooHR. |
| [List Time Off Policies](actions/list-time-off-policies.md) | read | Lists time off policies from BambooHR. |
| [List Time Off Policy Versions](actions/list-time-off-policy-versions.md) | read | Lists time off policy versions from BambooHR. |
| [List Time Off Request Comments](actions/list-time-off-request-comments.md) | read | Lists time off request comments from BambooHR. |
| [List Time Off Requests](actions/list-time-off-requests.md) | read | Lists time off requests from BambooHR. |

### Time Off Balances

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Off Balance](actions/get-time-off-balance.md) | read | Retrieves an employee's time off balances from BambooHR. |

### Time Off Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Add Time Off Request](actions/add-time-off-request.md) | create | Creates a time off request for an employee in BambooHR. |
| [Change Request Status](actions/change-request-status.md) | update | Updates a time off request status in BambooHR. |
| [Get Time Off Requests](actions/get-time-off-requests.md) | read | Retrieves time off requests from BambooHR. |
| [Get Who's Out](actions/get-whos-out.md) | read | Retrieves who's out entries and holidays from BambooHR. |

### Time Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Break](actions/get-break.md) | read | Retrieves break from BambooHR. |
| [Get Break Policy](actions/get-break-policy.md) | read | Retrieves break policy from BambooHR. |
| [Get Clock Entry](actions/get-clock-entry.md) | read | Retrieves clock entry from BambooHR. |
| [Get Employee Enrollment](actions/get-employee-enrollment.md) | read | Retrieves employee enrollment from BambooHR. |
| [Get Hour Entry](actions/get-hour-entry.md) | read | Retrieves hour entry from BambooHR. |
| [Get Time Tracking Configuration](actions/get-time-tracking-configuration.md) | read | Retrieves time tracking configuration from BambooHR. |
| [Get Time Tracking Import](actions/get-time-tracking-import.md) | read | Retrieves time tracking import from BambooHR. |
| [Get Time Tracking Import Row](actions/get-time-tracking-import-row.md) | read | Retrieves time tracking import row from BambooHR. |
| [Get Time Tracking Kiosk](actions/get-time-tracking-kiosk.md) | read | Retrieves time tracking kiosk from BambooHR. |
| [Get Time Tracking Project](actions/get-time-tracking-project.md) | read | Retrieves time tracking project from BambooHR. |
| [Get Time Tracking Shift Differential](actions/get-time-tracking-shift-differential.md) | read | Retrieves time tracking shift differential from BambooHR. |
| [Get Time Tracking Task](actions/get-time-tracking-task.md) | read | Retrieves time tracking task from BambooHR. |
| [Get Time Tracking Time Clock](actions/get-time-tracking-time-clock.md) | read | Retrieves time tracking time clock from BambooHR. |
| [Get Timesheet](actions/get-timesheet.md) | read | Retrieves timesheet from BambooHR. |
| [Get Timesheet Summary](actions/get-timesheet-summary.md) | read | Retrieves timesheet summary from BambooHR. |
| [List Break Assessments](actions/list-break-assessments.md) | read | Lists break assessments from BambooHR. |
| [List Break Policies](actions/list-break-policies.md) | read | Lists break policies from BambooHR. |
| [List Break Policy Employees](actions/list-break-policy-employees.md) | read | Lists break policy employees from BambooHR. |
| [List Breaks for Break Policy](actions/list-breaks-for-break-policy.md) | read | Lists breaks for break policy from BambooHR. |
| [List Clock Entries](actions/list-clock-entries.md) | read | Lists clock entries from BambooHR. |
| [List Employee Break Availabilities](actions/list-employee-break-availabilities.md) | read | Lists employee break availabilities from BambooHR. |
| [List Employee Break Policies](actions/list-employee-break-policies.md) | read | Lists employee break policies from BambooHR. |
| [List Enrolled Employees](actions/list-enrolled-employees.md) | read | Lists enrolled employees from BambooHR. |
| [List Hour Entries](actions/list-hour-entries.md) | read | Lists hour entries from BambooHR. |
| [List Time Tracking Configurations](actions/list-time-tracking-configurations.md) | read | Lists time tracking configurations from BambooHR. |
| [List Time Tracking Import Rows](actions/list-time-tracking-import-rows.md) | read | Lists time tracking import rows from BambooHR. |
| [List Time Tracking Imports](actions/list-time-tracking-imports.md) | read | Lists time tracking imports from BambooHR. |
| [List Time Tracking Kiosks](actions/list-time-tracking-kiosks.md) | read | Lists time tracking kiosks from BambooHR. |
| [List Time Tracking Project Tasks](actions/list-time-tracking-project-tasks.md) | read | Lists time tracking project tasks from BambooHR. |
| [List Time Tracking Projects](actions/list-time-tracking-projects.md) | read | Lists time tracking projects from BambooHR. |
| [List Time Tracking Shift Differentials](actions/list-time-tracking-shift-differentials.md) | read | Lists time tracking shift differentials from BambooHR. |
| [List Time Tracking Time Clocks](actions/list-time-tracking-time-clocks.md) | read | Lists time tracking time clocks from BambooHR. |
| [List Timesheet Entries](actions/list-timesheet-entries.md) | read | Lists timesheet entries from BambooHR. |
| [List Timesheets](actions/list-timesheets.md) | read | Lists timesheets from BambooHR. |

### Total Rewards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Printable Total Rewards Statement](actions/get-printable-total-rewards-statement.md) | read | Retrieves printable total rewards statement from BambooHR. |
| [Get Total Rewards Profile Availability](actions/get-total-rewards-profile-availability.md) | read | Retrieves total rewards profile availability from BambooHR. |
| [Get Total Rewards Statement](actions/get-total-rewards-statement.md) | read | Retrieves total rewards statement from BambooHR. |

### Training

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Training Records](actions/list-employee-training-records.md) | read | Lists employee training records from BambooHR. |
| [List Training Categories](actions/list-training-categories.md) | read | Lists training categories from BambooHR. |
| [List Training Types](actions/list-training-types.md) | read | Lists training types from BambooHR. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read | Retrieves a list of users from BambooHR. |

### Webhooks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves webhook from BambooHR. |
| [List Monitor Fields](actions/list-monitor-fields.md) | read | Lists monitor fields from BambooHR. |
| [List Webhook Logs](actions/list-webhook-logs.md) | read | Lists webhook logs from BambooHR. |
| [List Webhook Post Fields](actions/list-webhook-post-fields.md) | read | Lists webhook post fields from BambooHR. |
| [List Webhooks](actions/list-webhooks.md) | read | Lists webhooks from BambooHR. |

