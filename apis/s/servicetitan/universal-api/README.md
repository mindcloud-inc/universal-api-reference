# <img src="https://images.mindcloud.co/apps/icons/service-titan_1777386591371.png" alt="ServiceTitan logo" width="28" height="28"> ServiceTitan: Universal API

ServiceTitan is a cloud-based software platform for home and commercial service businesses that manages customers, jobs, scheduling, dispatching, invoicing, payments, and other field service operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/servicetitan/latest
- **Category:** Support / Field Service
- **Actions:** 152
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://developer.servicetitan.io/api-details/#api=tenant-crm-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Activity Codes](actions/list-activity-codes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-activity-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (152)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | read |  |

### Accounting

| Action | Operation | Description |
| --- | --- | --- |
| [Create GL Account](actions/create-gl-account.md) | create | Creates a new General Ledger account |
| [Create Payment](actions/create-payment.md) | create | Creates a new payment in ServiceTitan. |
| [Get GL Account Types](actions/get-gl-account-types.md) | read | Retrieves General Ledger account types that match the given criteria |
| [Get GL Accounts](actions/get-gl-accounts.md) | read | Retrieves General Ledger accounts that match the given criteria |
| [Get Payment Types](actions/get-payment-types.md) | read |  |
| [Get Payments](actions/get-payments.md) | read | Gets a paginated list of payments |
| [Get Well-Known GL Accounts](actions/get-well-known-gl-accounts.md) | read | Retrieves the tenant's well-known General Ledger accounts (CreditCardPayable, UncategorizedExpense), resolved by the authoritative… |
| [Update GL Account](actions/update-gl-account.md) | update | Updates General Ledger account. |
| [Update Payment](actions/update-payment.md) | update | Updates an existing payment in ServiceTitan. |
| [Update Payment Status](actions/update-payment-status.md) | update | Updates a payment status in ServiceTitan. |
| [Writeback Invoice as Exported](actions/writeback-invoice-as-exported.md) | update |  |

### Ap Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Mark AP Bills as Exported](actions/mark-ap-bills-as-exported.md) | update |  |
| [Update AP Bill Custom Fields](actions/update-ap-bill-custom-fields.md) | update |  |

### Ap Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Mark AP Credits as Exported](actions/mark-ap-credits-as-exported.md) | update | Marks the specified AP credits as exported in ServiceTitan. |

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Appointment Assignments](actions/get-appointment-assignments.md) | read |  |
| [Get Appointment by Id](actions/get-appointment-by-id.md) | read | Retrieves an appointment from ServiceTitan by ID. |
| [Get Appointments](actions/get-appointments.md) | read |  |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [List AP Bills](actions/list-ap-bills.md) | read | Lists AP bills with line items and accounting details. Filter by bill type, sync status, and creation or modification dates. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create |  |
| [Get Booking Providers](actions/get-booking-providers.md) | read |  |
| [Get Bookings](actions/get-bookings.md) | read |  |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor AP Credits](actions/get-vendor-ap-credits.md) | read | Retrieves vendor bills from ServiceTitan. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Contact](actions/create-customer-contact.md) | create | Creates a new customer contact in ServiceTitan. |

### Customer Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Update Customer Contact](actions/update-customer-contact.md) | update |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in ServiceTitan. |
| [Get Custom Fields For Customer](actions/get-custom-fields-by-customer.md) | read | Retrieves customer custom fields from ServiceTitan. |
| [Get Custom Fields For Job](actions/get-custom-fields-for-job.md) | read | Retrieves job custom fields from ServiceTitan. |
| [Get Customer By Id](actions/get-customer-by-id.md) | read |  |
| [Get Customers](actions/get-customers.md) | read |  |
| [List Customer Contact](actions/list-customer-contact.md) | read | Retrieves contacts from ServiceTitan for a customer. |
| [List Customers Contacts](actions/list-customers-contacts.md) | read | Retrieves customer contacts from ServiceTitan. |
| [List Customers With External Data](actions/list-customers-with-external-data.md) | read |  |
| [Update Costumer](actions/update-costumer.md) | update | Updates an existing customer in ServiceTitan. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in ServiceTitan. |

### Deposits

| Action | Operation | Description |
| --- | --- | --- |
| [List Deposits](actions/list-deposits.md) | read | Retrieves bank deposits and their accounting details from ServiceTitan. |

### Discount And Fees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discount and Fees](actions/get-discount-and-fees.md) | read | Retrieves pricebook discounts and fees from ServiceTitan. |

### Employee Payroll Runs

| Action | Operation | Description |
| --- | --- | --- |
| [List Gross Pay Items](actions/list-gross-pay-items.md) | read | Retrieves gross pay items from ServiceTitan. |

### Estimates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create |  |
| [Get Estimate](actions/get-estimate.md) | read | Retrieve a ServiceTitan estimate by its required Estimate ID, including status, project and job references, totals, and line-item details. |
| [Get Estimates](actions/get-estimates.md) | read | Retrieve paginated ServiceTitan estimates with project, job, creation and modification date filters, including estimate line items. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forms Submissions](actions/get-forms-submissions.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forms](actions/get-forms.md) | read |  |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor Bills](actions/get-vendor-bills.md) | read | Retrieves vendor bills from ServiceTitan. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Export Adjustments](actions/export-adjustments.md) | read |  |
| [Export Purchase Orders](actions/export-purchase-orders.md) | read |  |
| [Export Returns](actions/export-returns.md) | read |  |
| [Export Transfers](actions/export-transfers.md) | read |  |
| [Get Item Receipts](actions/get-item-receipts.md) | read |  |
| [Get Purchase Orders](actions/get-purchase-orders.md) | read |  |
| [Get Returns](actions/get-returns.md) | read |  |
| [List Vendors](actions/get-vendors.md) | read | Retrieves vendors from ServiceTitan. |
| [List Purchase Order Types](actions/list-purchase-order-types.md) | read | Retrieves purchase order types from ServiceTitan. |
| [Add Vendor](actions/post-vendor.md) | create |  |
| [Update Vendor](actions/update-vendor.md) | update |  |

### Inventory Adjustments

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Adjustments](actions/list-inventory-adjustments.md) | read | Retrieves inventory adjustments from ServiceTitan. |

### Inventory Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transfers](actions/get-transfers.md) | read | Get inventory transfers, including lookup by up to 50 IDs, with job links, item quantities and costs. |

### Invoice Item

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Invoice Item](actions/delete-invoice-item.md) | delete |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Adjustment Invoice](actions/create-adjustment-invoice.md) | create |  |
| [Get Invoices](actions/get-invoices.md) | read | Retrieves invoices from ServiceTitan. |
| [Get Invoices By Job Id](actions/get-invoices-by-job-id.md) | read | Retrieves invoices from ServiceTitan by job ID. |
| [Mark Invoice as Exported](actions/mark-invoice-as-exported.md) | update | Update Invoice record. |
| [Update Invoice](actions/update-invoice.md) | update |  |
| [Update Invoice Items](actions/update-invoice-items.md) | update |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Note](actions/create-job-note.md) | create |  |
| [Export Job Notes](actions/export-job-notes.md) | read |  |
| [Get Job Notes](actions/get-job-notes.md) | read |  |
| [Get Report Category Reports](actions/get-report-category-reports.md) | create |  |
| [Update Job](actions/update-job.md) | update | Updates an existing job in ServiceTitan. |
| [Upload Job Attachment](actions/upload-job-attachment.md) | create | https://developer.servicetitan.io/docs/apis/tenant-forms-v2/endpoints/Jobs_CreateAttachment |

### Job Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Reasons](actions/job-booking-get-call-reasons.md) | read |  |

### Job Planning

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Create Project](actions/create-project.md) | create |  |
| [Create Project Note](actions/create-project-note.md) | create |  |
| [Get Job Types](actions/get-job-types.md) | read |  |
| [Get Projects](actions/get-projects.md) | read |  |
| [Get Job](actions/job-planning-get-job.md) | read |  |
| [Get Jobs](actions/job-planning-get-jobs.md) | read |  |

### Journal Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Journal Entries](actions/get-journal-entries.md) | read | Gets a list of journal entries. |
| [Get Journal Entries Details](actions/get-journal-entries-details.md) | read | Gets a list of journal entry items aggregated by account, business unit, transaction and pricebook item. |
| [Get Journal Entries Summary](actions/get-journal-entries-summary.md) | read | Gets a list of journal entry items aggregated by account and business unit. |
| [Update Journal Entry Sync Status](actions/update-journal-entry-sync-status.md) | update | Updates the sync status of a journal entry, for example marking it Synced after exporting it to an accounting system. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [Get Location By Id](actions/get-location-by-id.md) | read | Retrieves a location from ServiceTitan by ID. |
| [Get Locations](actions/get-locations.md) | read |  |

### Location Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location Contact](actions/create-location-contact.md) | create |  |
| [List Location Contacts](actions/list-location-contacts.md) | read |  |
| [Update Location Contact](actions/update-location-contact.md) | update |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Update Location](actions/update-location.md) | update |  |
| [Update Location Tags](actions/update-location-tags.md) | update |  |

### Marketing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaigns](actions/get-campaigns.md) | read | Gets a paginated list of campaigns |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Membership](actions/create-customer-membership.md) | create | Creates a customer membership sale in ServiceTitan. |
| [List Memberships](actions/list-memberships.md) | read | Retrieves customer memberships from ServiceTitan. |
| [Update Customer Membership](actions/update-customer-membership.md) | update | Updates an existing customer membership in ServiceTitan. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead Notes](actions/get-lead-notes.md) | read | Retrieves lead notes from ServiceTitan. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer Tag](actions/add-customer-tag.md) | create |  |
| [Get AP Credits](actions/get-ap-credits.md) | read | Retrieves AP credits from ServiceTitan. |
| [Get Credit Memo](actions/get-credit-memo.md) | read |  |
| [Get Payment Terms](actions/get-payment-terms.md) | read | Retrieves payment terms from ServiceTitan. |
| [Get Tax Zones](actions/get-tax-zones.md) | read | Retrieves tax zones from ServiceTitan. |
| [Get Technician Payroll Settings](actions/get-technician-payroll-settings.md) | read | Retrieves payroll settings from ServiceTitan for a technician. |
| [List Payroll by Employee ID](actions/list-payroll-by-employee-id.md) | read | Retrieves payrolls from ServiceTitan for an employee. |
| [List Payroll by Technician ID](actions/list-payroll-by-technician-id.md) | read | Retrieves payrolls from ServiceTitan for a technician. |
| [Update Employee Payroll Settings](actions/update-employee-payroll-settings.md) | update | Updates the employee payroll settings |
| [Update Technician Payroll Settings](actions/update-technician-payroll-settings.md) | update |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Update Payment Custom Fields](actions/new-action2.md) | update |  |

### Payroll Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payroll Adjustment](actions/create-payroll-adjustment.md) | create |  |
| [Get Payroll Adjustment By Id](actions/get-payroll-adjustment-by-id.md) | read | Retrieves a payroll adjustment from ServiceTitan by ID. |
| [Get Payroll Adjustments](actions/get-payroll-adjustments.md) | read | Retrieves payroll adjustments from ServiceTitan. |

### Payroll Runs

| Action | Operation | Description |
| --- | --- | --- |
| [List Payroll](actions/list-payroll.md) | read | Retrieves payrolls from ServiceTitan. |

### Pricebook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Equipment by Id](actions/get-equipment-by-id.md) | read |  |
| [Get Equipments](actions/get-equipments.md) | read | Retrieves pricebook equipment from ServiceTitan. |
| [Get Material by Id](actions/get-material-by-id.md) | read |  |
| [Get Materials](actions/get-materials.md) | read | Retrieves pricebook materials from ServiceTitan. |
| [Get Services by Id](actions/get-service-by-id.md) | read |  |
| [Get Services](actions/get-services.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Export Project Notes](actions/export-project-notes.md) | read |  |
| [Get Project](actions/get-project.md) | read |  |
| [Get Project Notes](actions/get-project-notes.md) | read |  |
| [Get Project Statuses](actions/get-project-statuses.md) | read | Retrieves project statuses from ServiceTitan. |
| [Get Project Sub Statuses](actions/get-project-sub-statuses.md) | read | Retrieves project substatuses from ServiceTitan. |
| [Get Project Types](actions/get-project-types.md) | read |  |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Update Purchase Order](actions/update-purchase-order.md) | update |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Update Purchase Order Custom Fields](actions/update-purchase-order-custom-fields.md) | update |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves a report definition from ServiceTitan. |
| [Get Report Data](actions/get-report-data.md) | read | Retrieves report data from ServiceTitan. |
| [List Dynamic Set Values](actions/list-dynamic-set-values.md) | read | Retrieves dynamic set values from ServiceTitan. |
| [List Report Categories](actions/list-report-categories.md) | read | Retrieves report categories from ServiceTitan. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from ServiceTitan by category. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business Units](actions/get-business-units.md) | read |  |
| [Get Employees](actions/get-employees.md) | read |  |
| [Update Employee](actions/update-employee.md) | update | Updates an existing employee in ServiceTitan. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task Management Data](actions/create-task-management-data.md) | read |  |
| [Get Tasks](actions/get-tasks.md) | read |  |

### Technician

| Action | Operation | Description |
| --- | --- | --- |
| [Create Technician](actions/create-technician.md) | create |  |
| [Get Technicians](actions/get-technicians.md) | read | Retrieves technicians from ServiceTitan. |
| [Technician Account Action](actions/technician-account-action.md) | update |  |
| [Update Technician](actions/update-technician.md) | update |  |

### Technician Skill

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Technician Skills](actions/assign-technician-skills.md) | update |  |
| [Create Technician Skill](actions/create-technician-skill.md) | create |  |
| [Delete Technician Skill](actions/delete-technician-skill.md) | delete |  |
| [Get Technician Skill](actions/get-technician-skill.md) | read |  |
| [List Technician Skills](actions/list-technician-skills.md) | read |  |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from ServiceTitan. |
| [List Activity Categories](actions/list-activity-categories.md) | read | Retrieves activity categories from ServiceTitan. |
| [List Activity Codes](actions/list-activity-codes.md) | read | Retrieves activity codes from ServiceTitan. |
| [List Activity Types](actions/list-activity-types.md) | read | Retrieves activity types from ServiceTitan. |
| [List Non-Job Payroll Timesheets](actions/list-non-job-payroll-timesheets.md) | read | Retrieves non-job payroll timesheets from ServiceTitan. |
| [List Payroll Timesheets](actions/list-payroll-timesheets.md) | read | Retrieves payroll job timesheets from ServiceTitan. |
| [List Timesheet Codes](actions/list-timesheet-codes.md) | read | Retrieves timesheet codes from ServiceTitan. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Update Vendor Custom Fields](actions/new-action1.md) | update |  |

