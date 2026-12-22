# <img src="https://images.mindcloud.co/apps/icons/avaza_1774030619648.png" alt="Avaza logo" width="28" height="28"> Avaza: Universal API

Manage projects, tasks, timesheets, expenses, invoices, and estimates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/avaza/latest
- **Category:** Productivity / Project Management
- **Actions:** 94
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.avaza.com
- **Vendor API docs:** https://api.avaza.com/swagger/ui/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avaza/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (94)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from Avaza. |

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill](actions/create-bill.md) | create | Creates a new bill in Avaza. |
| [Get Bill](actions/get-bill.md) | read | Retrieves bill from Avaza. |
| [List Bills](actions/list-bills.md) | read | Retrieves bills from Avaza. |

### Bill Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill Payment](actions/create-bill-payment.md) | create | Creates a new bill payment in Avaza. |
| [Get Bill Payment](actions/get-bill-payment.md) | read | Retrieves bill payment from Avaza. |
| [List Bill Payments](actions/list-bill-payments.md) | read | Retrieves bill payments from Avaza. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Avaza. |
| [Get Company](actions/get-company.md) | read | Retrieves company from Avaza. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Avaza. |
| [List Companies Lookup](actions/list-companies-lookup.md) | read | Retrieves companies lookup entries from Avaza. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Avaza. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Avaza. |
| [Get Contact](actions/get-contact.md) | read | Retrieves contact from Avaza. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Avaza. |

### Credit Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Note](actions/get-credit-note.md) | read | Retrieves credit note from Avaza. |
| [List Credit Notes](actions/list-credit-notes.md) | read | Retrieves credit notes from Avaza. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from Avaza. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in Avaza. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves estimate from Avaza. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from Avaza. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates a new expense in Avaza. |
| [Create Expense Attachment](actions/create-expense-attachment.md) | create | Uploads an expense attachment to Avaza. |
| [Delete Expense](actions/delete-expense.md) | delete | Deletes an existing expense from Avaza. |
| [Get Expense](actions/get-expense.md) | read | Retrieves expense from Avaza. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from Avaza. |
| [Submit Expenses for Approval](actions/submit-expenses-for-approval.md) | update | Submits expenses for approval in Avaza. |
| [Update Expense](actions/update-expense.md) | update | Updates an existing expense in Avaza. |

### Expense Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Categories](actions/list-expense-categories.md) | read | Retrieves expense categories from Avaza. |

### Expense Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Groups Lookup](actions/list-expense-groups-lookup.md) | read | Retrieves expense groups lookup entries from Avaza. |

### Expense Merchant

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Merchants Lookup](actions/list-expense-merchants-lookup.md) | read | Retrieves expense merchants lookup entries from Avaza. |

### Expense Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Expense Payment Methods Lookup](actions/list-expense-payment-methods-lookup.md) | read | Retrieves expense payment methods lookup entries from Avaza. |

### Expense Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expense Summary](actions/get-expense-summary.md) | read | Retrieves aggregated expense data from Avaza. |

### Fixed Amount

| Action | Operation | Description |
| --- | --- | --- |
| [List Fixed Amounts](actions/list-fixed-amounts.md) | read | Retrieves fixed-amount entries from Avaza. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory](actions/get-inventory.md) | read | Retrieves inventory from Avaza. |
| [List Inventories](actions/list-inventories.md) | read | Retrieves inventory items from Avaza. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Avaza. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves invoice from Avaza. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Avaza. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Avaza. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create | Creates a new payment in Avaza. |
| [Get Payment](actions/get-payment.md) | read | Retrieves payment from Avaza. |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Avaza. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Avaza. |
| [Get Project](actions/get-project.md) | read | Retrieves project from Avaza. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Avaza. |
| [List Projects Lookup](actions/list-projects-lookup.md) | read | Retrieves projects lookup entries from Avaza. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Avaza. |

### Project Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Member](actions/create-project-member.md) | create | Creates a new project member in Avaza. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project members from Avaza. |
| [Update Project Member](actions/update-project-member.md) | update | Updates an existing project member in Avaza. |

### Project Timesheet Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Timesheet Category](actions/create-project-timesheet-category.md) | create | Creates a new project timesheet category in Avaza. |
| [List Project Timesheet Categories](actions/list-project-timesheet-categories.md) | read | Retrieves project timesheet categories from Avaza. |
| [Update Project Timesheet Category](actions/update-project-timesheet-category.md) | update | Updates an existing project timesheet category in Avaza. |

### Recurring Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recurring Invoice](actions/get-recurring-invoice.md) | read | Retrieves recurring invoice from Avaza. |
| [List Recurring Invoices](actions/list-recurring-invoices.md) | read | Retrieves recurring invoices from Avaza. |

### Schedule Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedule Assignments](actions/list-schedule-assignments.md) | read | Retrieves schedule assignments from Avaza. |

### Schedule Series

| Action | Operation | Description |
| --- | --- | --- |
| [Create Leave Booking](actions/create-leave-booking.md) | create | Creates a leave booking in Avaza. |
| [Create Schedule Booking](actions/create-schedule-booking.md) | create | Creates a project work booking in Avaza. |
| [Delete Schedule Series](actions/delete-schedule-series.md) | delete | Deletes an existing schedule series from Avaza. |
| [List Schedule Series](actions/list-schedule-series.md) | read | Retrieves schedule series from Avaza. |
| [List Schedule Series By IDs](actions/list-schedule-series-by-ids.md) | read | Retrieves schedule series by IDs from Avaza. |
| [Update Leave Booking](actions/update-leave-booking.md) | update | Updates an existing leave booking in Avaza. |
| [Update Schedule Booking](actions/update-schedule-booking.md) | update | Updates an existing schedule booking in Avaza. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Create Section](actions/create-section.md) | create | Creates a new section in Avaza. |
| [Delete Section](actions/delete-section.md) | delete | Deletes an existing section from Avaza. |
| [List Sections](actions/list-sections.md) | read | Retrieves sections from Avaza. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Avaza. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Avaza. |
| [Get Task](actions/get-task.md) | read | Retrieves task from Avaza. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Avaza. |
| [List Tasks Lookup](actions/list-tasks-lookup.md) | read | Retrieves tasks lookup entries from Avaza. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Avaza. |

### Task Discussion

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Discussions](actions/list-task-discussions.md) | read | Retrieves task discussion messages from Avaza. |

### Task Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Statuses](actions/list-task-statuses.md) | read | Retrieves task statuses from Avaza. |

### Task Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Types](actions/list-task-types.md) | read | Retrieves task types from Avaza. |

### Tax

| Action | Operation | Description |
| --- | --- | --- |
| [List Taxes](actions/list-taxes.md) | read | Retrieves taxes from Avaza. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timesheet](actions/create-timesheet.md) | create | Creates a new timesheet in Avaza. |
| [Delete Timesheet](actions/delete-timesheet.md) | delete | Deletes an existing timesheet from Avaza. |
| [Get Timesheet](actions/get-timesheet.md) | read | Retrieves timesheet from Avaza. |
| [List Deleted Timesheets](actions/list-deleted-timesheets.md) | read | Retrieves deleted timesheet entries from Avaza. |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves timesheets from Avaza. |
| [Update Timesheet](actions/update-timesheet.md) | update | Updates an existing timesheet in Avaza. |

### Timesheet Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Timesheets for Approval](actions/submit-timesheets-for-approval.md) | update | Submits timesheets for approval in Avaza. |

### Timesheet Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timesheet Summary](actions/get-timesheet-summary.md) | read | Retrieves aggregated timesheet data from Avaza. |

### Timesheet Timer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Running Timesheet Timer](actions/get-running-timesheet-timer.md) | read | Retrieves the running timesheet timer from Avaza. |
| [Start Timesheet Timer](actions/start-timesheet-timer.md) | update | Starts a timesheet timer in Avaza. |
| [Stop Timesheet Timer](actions/stop-timesheet-timer.md) | update | Stops a running timesheet timer in Avaza. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List User Profiles](actions/list-user-profiles.md) | read | Retrieves user profiles from Avaza. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Avaza. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Avaza. |
| [Delete Webhook By URL](actions/delete-webhook-by-url.md) | delete | Deletes a webhook from Avaza by callback URL. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves webhook from Avaza. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Avaza. |

