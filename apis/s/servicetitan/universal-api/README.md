# <img src="https://images.mindcloud.co/apps/icons/service-titan_1777386591371.png" alt="ServiceTitan logo" width="28" height="28"> ServiceTitan: Universal API

ServiceTitan is a cloud-based software platform for home and commercial service businesses that manages customers, jobs, scheduling, dispatching, invoicing, payments, and other field service operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/servicetitan/latest
- **Category:** Support / Field Service
- **Actions:** 147
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://developer.servicetitan.io/api-details/#api=tenant-crm-v2

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Activity Codes](actions/list-activity-codes.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/list-activity-codes?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (147)

### Access Tokens

| Action | Method | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | GET |  |

### Accounting

| Action | Method | Description |
| --- | --- | --- |
| [Create GL Account](actions/create-gl-account.md) | POST | Creates a new General Ledger account |
| [Create Payment](actions/create-payment.md) | POST | Creates a new payment in ServiceTitan. |
| [Get GL Account Types](actions/get-gl-account-types.md) | GET | Retrieves General Ledger account types that match the given criteria |
| [Get GL Accounts](actions/get-gl-accounts.md) | GET | Retrieves General Ledger accounts that match the given criteria |
| [Get Payment Types](actions/get-payment-types.md) | GET |  |
| [Get Payments](actions/get-payments.md) | GET | Gets a paginated list of payments |
| [Get Well-Known GL Accounts](actions/get-well-known-gl-accounts.md) | GET | Retrieves the tenant's well-known General Ledger accounts (CreditCardPayable, UncategorizedExpense), resolved by the authoritative… |
| [Update GL Account](actions/update-gl-account.md) | PUT | Updates General Ledger account. |
| [Update Payment](actions/update-payment.md) | PUT | Updates an existing payment in ServiceTitan. |
| [Update Payment Status](actions/update-payment-status.md) | PUT | Updates a payment status in ServiceTitan. |
| [Writeback Invoice as Exported](actions/writeback-invoice-as-exported.md) | PUT |  |

### Ap Bill

| Action | Method | Description |
| --- | --- | --- |
| [Mark AP Bills as Exported](actions/mark-ap-bills-as-exported.md) | PUT |  |
| [Update AP Bill Custom Fields](actions/update-ap-bill-custom-fields.md) | PUT |  |

### Ap Credit

| Action | Method | Description |
| --- | --- | --- |
| [Mark AP Credits as Exported](actions/mark-ap-credits-as-exported.md) | PUT | Marks the specified AP credits as exported in ServiceTitan. |

### Appointment

| Action | Method | Description |
| --- | --- | --- |
| [Get Appointment Assignments](actions/get-appointment-assignments.md) | GET |  |
| [Get Appointment by Id](actions/get-appointment-by-id.md) | GET | Retrieves an appointment from ServiceTitan by ID. |
| [Get Appointments](actions/get-appointments.md) | GET |  |

### Bills

| Action | Method | Description |
| --- | --- | --- |
| [List AP Bills](actions/list-ap-bills.md) | GET | Lists AP bills with line items and accounting details. Filter by bill type, sync status, and creation or modification dates. |

### Booking

| Action | Method | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | POST |  |
| [Get Booking Providers](actions/get-booking-providers.md) | GET |  |
| [Get Bookings](actions/get-bookings.md) | GET |  |

### Credit Notes

| Action | Method | Description |
| --- | --- | --- |
| [Get Vendor AP Credits](actions/get-vendor-ap-credits.md) | GET | Retrieves vendor bills from ServiceTitan. |

### Customer

| Action | Method | Description |
| --- | --- | --- |
| [Create Customer Contact](actions/create-customer-contact.md) | POST | Creates a new customer contact in ServiceTitan. |

### Customers

| Action | Method | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | POST | Creates a new customer in ServiceTitan. |
| [Get Custom Fields For Customer](actions/get-custom-fields-by-customer.md) | GET | Retrieves customer custom fields from ServiceTitan. |
| [Get Custom Fields For Job](actions/get-custom-fields-for-job.md) | GET | Retrieves job custom fields from ServiceTitan. |
| [Get Customer By Id](actions/get-customer-by-id.md) | GET |  |
| [Get Customers](actions/get-customers.md) | GET |  |
| [List Customer Contact](actions/list-customer-contact.md) | GET | Retrieves contacts from ServiceTitan for a customer. |
| [List Customers Contacts](actions/list-customers-contacts.md) | GET | Retrieves customer contacts from ServiceTitan. |
| [List Customers With External Data](actions/list-customers-with-external-data.md) | GET |  |
| [Update Costumer](actions/update-costumer.md) | PUT | Updates an existing customer in ServiceTitan. |
| [Update Customer](actions/update-customer.md) | PUT | Updates an existing customer in ServiceTitan. |

### Deposits

| Action | Method | Description |
| --- | --- | --- |
| [List Deposits](actions/list-deposits.md) | GET | Retrieves bank deposits and their accounting details from ServiceTitan. |

### Discount And Fees

| Action | Method | Description |
| --- | --- | --- |
| [Get Discount and Fees](actions/get-discount-and-fees.md) | GET | Retrieves pricebook discounts and fees from ServiceTitan. |

### Employee Payroll Runs

| Action | Method | Description |
| --- | --- | --- |
| [List Gross Pay Items](actions/list-gross-pay-items.md) | GET | Retrieves gross pay items from ServiceTitan. |

### Estimates

| Action | Method | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | POST |  |
| [Get Estimate](actions/get-estimate.md) | GET | Retrieve a ServiceTitan estimate by its required Estimate ID, including status, project and job references, totals, and line-item details. |
| [Get Estimates](actions/get-estimates.md) | GET | Retrieve paginated ServiceTitan estimates with project, job, creation and modification date filters, including estimate line items. |

### Form Submissions

| Action | Method | Description |
| --- | --- | --- |
| [Get Forms Submissions](actions/get-forms-submissions.md) | GET |  |

### Forms

| Action | Method | Description |
| --- | --- | --- |
| [Get Forms](actions/get-forms.md) | GET |  |

### Inventories

| Action | Method | Description |
| --- | --- | --- |
| [Get Vendor Bills](actions/get-vendor-bills.md) | GET | Retrieves vendor bills from ServiceTitan. |

### Inventory

| Action | Method | Description |
| --- | --- | --- |
| [Export Adjustments](actions/export-adjustments.md) | GET |  |
| [Export Purchase Orders](actions/export-purchase-orders.md) | GET |  |
| [Export Returns](actions/export-returns.md) | GET |  |
| [Export Transfers](actions/export-transfers.md) | GET |  |
| [Get Item Receipts](actions/get-item-receipts.md) | GET |  |
| [Get Purchase Orders](actions/get-purchase-orders.md) | GET |  |
| [Get Returns](actions/get-returns.md) | GET |  |
| [List Vendors](actions/get-vendors.md) | GET | Retrieves vendors from ServiceTitan. |
| [List Purchase Order Types](actions/list-purchase-order-types.md) | GET | Retrieves purchase order types from ServiceTitan. |
| [Add Vendor](actions/post-vendor.md) | POST |  |
| [Update Vendor](actions/update-vendor.md) | PUT |  |

### Inventory Adjustments

| Action | Method | Description |
| --- | --- | --- |
| [List Inventory Adjustments](actions/list-inventory-adjustments.md) | GET | Retrieves inventory adjustments from ServiceTitan. |

### Inventory Transfer

| Action | Method | Description |
| --- | --- | --- |
| [Get Transfers](actions/get-transfers.md) | GET | Get inventory transfers, including lookup by up to 50 IDs, with job links, item quantities and costs. |

### Invoice Item

| Action | Method | Description |
| --- | --- | --- |
| [Delete Invoice Item](actions/delete-invoice-item.md) | DELETE |  |

### Invoices

| Action | Method | Description |
| --- | --- | --- |
| [Create Adjustment Invoice](actions/create-adjustment-invoice.md) | POST |  |
| [Get Invoices](actions/get-invoices.md) | GET | Retrieves invoices from ServiceTitan. |
| [Get Invoices By Job Id](actions/get-invoices-by-job-id.md) | GET | Retrieves invoices from ServiceTitan by job ID. |
| [Mark Invoice as Exported](actions/mark-invoice-as-exported.md) | PUT | Update Invoice record. |
| [Update Invoice](actions/update-invoice.md) | PUT |  |
| [Update Invoice Items](actions/update-invoice-items.md) | PUT |  |

### Job

| Action | Method | Description |
| --- | --- | --- |
| [Create Job Note](actions/create-job-note.md) | POST |  |
| [Export Job Notes](actions/export-job-notes.md) | GET |  |
| [Get Job Notes](actions/get-job-notes.md) | GET |  |
| [Get Report Category Reports](actions/get-report-category-reports.md) | POST |  |
| [Update Job](actions/update-job.md) | PUT | Updates an existing job in ServiceTitan. |
| [Upload Job Attachment](actions/upload-job-attachment.md) | POST | https://developer.servicetitan.io/docs/apis/tenant-forms-v2/endpoints/Jobs_CreateAttachment |

### Job Booking

| Action | Method | Description |
| --- | --- | --- |
| [Get Call Reasons](actions/job-booking-get-call-reasons.md) | GET |  |

### Job Planning

| Action | Method | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | POST |  |
| [Create Project](actions/create-project.md) | POST |  |
| [Create Project Note](actions/create-project-note.md) | POST |  |
| [Get Job Types](actions/get-job-types.md) | GET |  |
| [Get Projects](actions/get-projects.md) | GET |  |
| [Get Job](actions/job-planning-get-job.md) | GET |  |
| [Get Jobs](actions/job-planning-get-jobs.md) | GET |  |

### Journal Entries

| Action | Method | Description |
| --- | --- | --- |
| [Get Journal Entries](actions/get-journal-entries.md) | GET | Gets a list of journal entries. |
| [Get Journal Entries Details](actions/get-journal-entries-details.md) | GET | Gets a list of journal entry items aggregated by account, business unit, transaction and pricebook item. |
| [Get Journal Entries Summary](actions/get-journal-entries-summary.md) | GET | Gets a list of journal entry items aggregated by account and business unit. |
| [Update Journal Entry Sync Status](actions/update-journal-entry-sync-status.md) | PUT | Updates the sync status of a journal entry, for example marking it Synced after exporting it to an accounting system. |

### Location

| Action | Method | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | POST |  |
| [Get Location By Id](actions/get-location-by-id.md) | GET | Retrieves a location from ServiceTitan by ID. |
| [Get Locations](actions/get-locations.md) | GET |  |

### Locations

| Action | Method | Description |
| --- | --- | --- |
| [Update Location Tags](actions/update-location-tags.md) | PUT |  |

### Marketing

| Action | Method | Description |
| --- | --- | --- |
| [Get Campaigns](actions/get-campaigns.md) | GET | Gets a paginated list of campaigns |

### Membership

| Action | Method | Description |
| --- | --- | --- |
| [Create Customer Membership](actions/create-customer-membership.md) | POST | Creates a customer membership sale in ServiceTitan. |
| [List Memberships](actions/list-memberships.md) | GET | Retrieves customer memberships from ServiceTitan. |
| [Update Customer Membership](actions/update-customer-membership.md) | PUT | Updates an existing customer membership in ServiceTitan. |

### Notes

| Action | Method | Description |
| --- | --- | --- |
| [Get Lead Notes](actions/get-lead-notes.md) | GET | Retrieves lead notes from ServiceTitan. |

### Other

| Action | Method | Description |
| --- | --- | --- |
| [Add Customer Tag](actions/add-customer-tag.md) | POST |  |
| [Get AP Credits](actions/get-ap-credits.md) | GET | Retrieves AP credits from ServiceTitan. |
| [Get Credit Memo](actions/get-credit-memo.md) | GET |  |
| [Get Payment Terms](actions/get-payment-terms.md) | GET | Retrieves payment terms from ServiceTitan. |
| [Get Tax Zones](actions/get-tax-zones.md) | GET | Retrieves tax zones from ServiceTitan. |
| [Get Technician Payroll Settings](actions/get-technician-payroll-settings.md) | GET | Retrieves payroll settings from ServiceTitan for a technician. |
| [List Payroll by Employee ID](actions/list-payroll-by-employee-id.md) | GET | Retrieves payrolls from ServiceTitan for an employee. |
| [List Payroll by Technician ID](actions/list-payroll-by-technician-id.md) | GET | Retrieves payrolls from ServiceTitan for a technician. |
| [Update Employee Payroll Settings](actions/update-employee-payroll-settings.md) | PUT | Updates the employee payroll settings |
| [Update Technician Payroll Settings](actions/update-technician-payroll-settings.md) | PUT |  |

### Payments

| Action | Method | Description |
| --- | --- | --- |
| [Update Payment Custom Fields](actions/new-action2.md) | PUT |  |

### Payroll Adjustment

| Action | Method | Description |
| --- | --- | --- |
| [Create Payroll Adjustment](actions/create-payroll-adjustment.md) | POST |  |
| [Get Payroll Adjustment By Id](actions/get-payroll-adjustment-by-id.md) | GET | Retrieves a payroll adjustment from ServiceTitan by ID. |
| [Get Payroll Adjustments](actions/get-payroll-adjustments.md) | GET | Retrieves payroll adjustments from ServiceTitan. |

### Payroll Runs

| Action | Method | Description |
| --- | --- | --- |
| [List Payroll](actions/list-payroll.md) | GET | Retrieves payrolls from ServiceTitan. |

### Pricebook

| Action | Method | Description |
| --- | --- | --- |
| [Get Equipment by Id](actions/get-equipment-by-id.md) | GET |  |
| [Get Equipments](actions/get-equipments.md) | GET | Retrieves pricebook equipment from ServiceTitan. |
| [Get Material by Id](actions/get-material-by-id.md) | GET |  |
| [Get Materials](actions/get-materials.md) | GET | Retrieves pricebook materials from ServiceTitan. |
| [Get Services by Id](actions/get-service-by-id.md) | GET |  |
| [Get Services](actions/get-services.md) | GET |  |

### Project

| Action | Method | Description |
| --- | --- | --- |
| [Export Project Notes](actions/export-project-notes.md) | GET |  |
| [Get Project](actions/get-project.md) | GET |  |
| [Get Project Notes](actions/get-project-notes.md) | GET |  |
| [Get Project Statuses](actions/get-project-statuses.md) | GET | Retrieves project statuses from ServiceTitan. |
| [Get Project Sub Statuses](actions/get-project-sub-statuses.md) | GET | Retrieves project substatuses from ServiceTitan. |
| [Get Project Types](actions/get-project-types.md) | GET |  |

### Purchase Order

| Action | Method | Description |
| --- | --- | --- |
| [Update Purchase Order](actions/update-purchase-order.md) | PUT |  |

### Purchase Orders

| Action | Method | Description |
| --- | --- | --- |
| [Update Purchase Order Custom Fields](actions/update-purchase-order-custom-fields.md) | PUT |  |

### Reports

| Action | Method | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | GET | Retrieves a report definition from ServiceTitan. |
| [Get Report Data](actions/get-report-data.md) | GET | Retrieves report data from ServiceTitan. |
| [List Dynamic Set Values](actions/list-dynamic-set-values.md) | GET | Retrieves dynamic set values from ServiceTitan. |
| [List Report Categories](actions/list-report-categories.md) | GET | Retrieves report categories from ServiceTitan. |
| [List Reports](actions/list-reports.md) | GET | Retrieves reports from ServiceTitan by category. |

### Settings

| Action | Method | Description |
| --- | --- | --- |
| [Get Business Units](actions/get-business-units.md) | GET |  |
| [Get Employees](actions/get-employees.md) | GET |  |
| [Update Employee](actions/update-employee.md) | PUT | Updates an existing employee in ServiceTitan. |

### Tasks

| Action | Method | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | POST |  |
| [Get Task Management Data](actions/create-task-management-data.md) | GET |  |
| [Get Tasks](actions/get-tasks.md) | GET |  |

### Technician

| Action | Method | Description |
| --- | --- | --- |
| [Create Technician](actions/create-technician.md) | POST |  |
| [Get Technicians](actions/get-technicians.md) | GET | Retrieves technicians from ServiceTitan. |
| [Technician Account Action](actions/technician-account-action.md) | PUT |  |
| [Update Technician](actions/update-technician.md) | PUT |  |

### Technician Skill

| Action | Method | Description |
| --- | --- | --- |
| [Assign Technician Skills](actions/assign-technician-skills.md) | PUT |  |
| [Create Technician Skill](actions/create-technician-skill.md) | POST |  |
| [Delete Technician Skill](actions/delete-technician-skill.md) | DELETE |  |
| [Get Technician Skill](actions/get-technician-skill.md) | GET |  |
| [List Technician Skills](actions/list-technician-skills.md) | GET |  |

### Timesheets

| Action | Method | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | GET | Retrieves activities from ServiceTitan. |
| [List Activity Categories](actions/list-activity-categories.md) | GET | Retrieves activity categories from ServiceTitan. |
| [List Activity Codes](actions/list-activity-codes.md) | GET | Retrieves activity codes from ServiceTitan. |
| [List Activity Types](actions/list-activity-types.md) | GET | Retrieves activity types from ServiceTitan. |
| [List Non-Job Payroll Timesheets](actions/list-non-job-payroll-timesheets.md) | GET | Retrieves non-job payroll timesheets from ServiceTitan. |
| [List Payroll Timesheets](actions/list-payroll-timesheets.md) | GET | Retrieves payroll job timesheets from ServiceTitan. |
| [List Timesheet Codes](actions/list-timesheet-codes.md) | GET | Retrieves timesheet codes from ServiceTitan. |

### Vendors

| Action | Method | Description |
| --- | --- | --- |
| [Update Vendor Custom Fields](actions/new-action1.md) | PUT |  |

