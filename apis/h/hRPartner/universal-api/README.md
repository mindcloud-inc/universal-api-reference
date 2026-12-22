# <img src="https://images.mindcloud.co/apps/icons/h-rpartner_1775659015726.png" alt="HR Partner logo" width="28" height="28"> HR Partner: Universal API

Manage employee records, leave, recruitment, timesheets, and reviews

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hRPartner/latest
- **Category:** Human Resources / HRIS
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hrpartner.io
- **Vendor API docs:** https://developer.hrpartner.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Absence

| Action | Operation | Description |
| --- | --- | --- |
| [List Absences](actions/list-absences.md) | read |  |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Addresses](actions/list-employee-addresses.md) | read |  |

### Applicant

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Update Applicant](actions/add-or-update-applicant.md) | update |  |
| [Get Applicant](actions/get-applicant.md) | read |  |
| [List Applicants](actions/list-applicants.md) | read |  |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Update Application](actions/add-or-update-application.md) | update |  |
| [Get Application](actions/get-application.md) | read |  |
| [List Applications](actions/list-applications.md) | read |  |

### Application Stage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Stage Tracking](actions/get-application-stage-tracking.md) | read |  |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Assets](actions/list-assets.md) | read |  |

### Benefit

| Action | Operation | Description |
| --- | --- | --- |
| [List Benefits](actions/list-benefits.md) | read |  |

### Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [List Checklists](actions/list-checklists.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Contacts](actions/list-employee-contacts.md) | read |  |

### Dependent

| Action | Operation | Description |
| --- | --- | --- |
| [List Dependents](actions/list-dependents.md) | read |  |

### Education

| Action | Operation | Description |
| --- | --- | --- |
| [List Education Records](actions/list-education-records.md) | read |  |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Update Employee](actions/add-or-update-employee.md) | update |  |
| [Get Employee](actions/get-employee.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |

### Expense Claim

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Claims](actions/list-expense-claims.md) | read |  |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [List Goals](actions/list-goals.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Listing](actions/get-job-listing.md) | read |  |
| [List Job Listings](actions/list-job-listings.md) | read |  |

### Leave Balance

| Action | Operation | Description |
| --- | --- | --- |
| [List Leave Balances](actions/list-leave-balances.md) | read |  |

### Leave Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leave Request](actions/get-leave-request.md) | read |  |
| [List Leave Requests](actions/list-leave-requests.md) | read |  |

### Library Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Library Categories](actions/list-library-categories.md) | read |  |

### Library Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Library Documents](actions/list-library-documents.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes](actions/list-notes.md) | read |  |

### Performance Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Performance Reviews](actions/list-performance-reviews.md) | read |  |

### Position

| Action | Operation | Description |
| --- | --- | --- |
| [List Positions](actions/list-positions.md) | read |  |

### Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reminder](actions/get-reminder.md) | read |  |
| [List Reminders](actions/list-reminders.md) | read |  |
| [Update Reminder](actions/update-reminder.md) | update |  |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Reviews](actions/list-reviews.md) | read |  |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [List Skills](actions/list-skills.md) | read |  |

### Timeclock Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Add Timeclock Entry](actions/add-timeclock-entry.md) | create |  |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timesheet](actions/get-timesheet.md) | read |  |
| [List Timesheets](actions/list-timesheets.md) | read |  |

### Training

| Action | Operation | Description |
| --- | --- | --- |
| [List Training Records](actions/list-training-records.md) | read |  |

