# ServiceTitan: Native API Reference

A consolidated summary of ServiceTitan's API configuration and 152 documented operations, with links to official documentation.

- **Official docs:** https://developer.servicetitan.io/api-details/#api=tenant-crm-v2
- **API base URL:** `https://{baseUrl}/`

## Authentication

### OAuth 2.0 client credentials

ServiceTitan uses the OAuth 2.0 client-credentials flow. Exchange the client ID and client secret for an access token, then send the resulting authorization value together with the application key. The tenant ID is part of each resource path, and credentials are environment-specific.

### Credentials

- **Client ID:** `clientId` · required
- **Client Secret:** `clientScrt` · required
- **App Key:** `appKey` · required
- **Tenant:** `tenant` · required
- **Development Environment:** `developmentEnvironment` · optional · Use this to switch to the dev environment for testing
- **App GUID:** `appGUID` · optional

Send these headers with each API request:

```http
ST-App-Key: <appKey>
Authorization: <custom.accessToken>
```

[Official authentication documentation](https://developer.servicetitan.io/docs/getting-started/first-api-call)

## API conventions

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

The next-page cursor is read from `continueFrom`. The current page number is read from `page`.

## Pagination

Use `pageSize` in the query string to set the page size (default 50; accepted range 1–1000). Use `page` in the query string to choose the page; numbering starts at 1.

## Endpoints (152 documented)

| Operation | Method & path | Vendor docs |
| --- | --- | --- |
| [Add Customer Tag](actions/add-customer-tag.md) | `POST crm/v2/tenant/{{credentials.tenant}}/customers/:customerId/tags/:tagTypeId` |  |
| [Assign Technician Skills](actions/assign-technician-skills.md) | `PATCH dispatch/v2/tenant/{{credentials.tenant}}/technician-skills` | [docs](https://developer.servicetitan.io/docs/apis/tenant-dispatch-v2/endpoints) |
| [Create Adjustment Invoice](actions/create-adjustment-invoice.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/invoices` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_CreateAdjustmentInvoice) |
| [Create Booking](actions/create-booking.md) | `POST crm/v2/tenant/{{credentials.tenant}}/booking-provider/:bookingProviderId/bookings` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Bookings_Create) |
| [Create Customer](actions/create-customer.md) | `POST crm/v2/tenant/{{credentials.tenant}}/customers` |  |
| [Create Customer Contact](actions/create-customer-contact.md) | `POST crm/v2/tenant/{{credentials.tenant}}/customers/:id/contacts` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_CreateContact) |
| [Create Customer Membership](actions/create-customer-membership.md) | `POST memberships/v2/tenant/{{credentials.tenant}}/memberships/sale` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-memberships-v2&operation=CustomerMemberships_Create) |
| [Create Estimate](actions/create-estimate.md) | `POST sales/v2/tenant/{{credentials.tenant}}/estimates` | [docs](https://developer.servicetitan.io/docs/apis/tenant-salestech-v2/endpoints/Estimates_Create) |
| [Create GL Account](actions/create-gl-account.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/gl-accounts` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_CreateAccount) |
| [Create Job](actions/create-job.md) | `POST jpm/v2/tenant/{{credentials.tenant}}/jobs` |  |
| [Create Job Note](actions/create-job-note.md) | `POST jpm/v2/tenant/{{credentials.tenant}}/jobs/:id/notes` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=Projects_CreateNote) |
| [Create Location](actions/create-location.md) | `POST crm/v2/tenant/{{credentials.tenant}}/locations` |  |
| [Create Location Contact](actions/create-location-contact.md) | `POST crm/v2/tenant/{{credentials.tenant}}/locations/:id/contacts` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Locations_CreateContact) |
| [Create Payment](actions/create-payment.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/payments` |  |
| [Create Payroll Adjustment](actions/create-payroll-adjustment.md) | `POST payroll/v2/tenant/{{credentials.tenant}}/payroll-adjustments` | [docs](https://developer.servicetitan.io/docs/apis/tenant-payroll-v2/endpoints/PayrollAdjustments_Create) |
| [Create Project](actions/create-project.md) | `POST jpm/v2/tenant/{{credentials.tenant}}/projects` | [docs](https://developer.servicetitan.io/apis/) |
| [Create Project Note](actions/create-project-note.md) | `POST jpm/v2/tenant/{{credentials.tenant}}/projects/:id/notes` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=Projects_CreateNote) |
| [Create Task](actions/create-task.md) | `POST taskmanagement/v2/tenant/{{credentials.tenant}}/tasks` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-task-management-v2&operation=Tasks_Create) |
| [Get Task Management Data](actions/create-task-management-data.md) | `GET taskmanagement/v2/tenant/{{credentials.tenant}}/data` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-task-management-v2&operation=Tasks_Create) |
| [Create Technician](actions/create-technician.md) | `POST settings/v2/tenant/{{credentials.tenant}}/technicians` | [docs](https://developer.servicetitan.io/docs/apis/tenant-settings-v2/endpoints/Technicians_Create) |
| [Create Technician Skill](actions/create-technician-skill.md) | `POST dispatch/v2/tenant/{{credentials.tenant}}/technician-skills` | [docs](https://developer.servicetitan.io/docs/apis/tenant-dispatch-v2/endpoints) |
| [Delete Invoice Item](actions/delete-invoice-item.md) | `DELETE accounting/v2/tenant/{{credentials.tenant}}/invoices/:invoiceId/items/:itemId` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_DeleteInvoiceItem) |
| [Delete Technician Skill](actions/delete-technician-skill.md) | `DELETE dispatch/v2/tenant/{{credentials.tenant}}/technician-skills/:id` | [docs](https://developer.servicetitan.io/docs/apis/tenant-dispatch-v2/endpoints) |
| [Export Adjustments](actions/export-adjustments.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/export/adjustments?:from&:includeRecentChanges` |  |
| [Export Job Notes](actions/export-job-notes.md) | `GET jpm/v2/tenant/{{credentials.tenant}}/export/job-notes` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=Export_JobNotes) |
| [Export Project Notes](actions/export-project-notes.md) | `GET jpm/v2/tenant/{{credentials.tenant}}/export/project-notes` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=Export_JobNotes) |
| [Export Purchase Orders](actions/export-purchase-orders.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/export/purchase-orders?:from&:includeRecentChanges` |  |
| [Export Returns](actions/export-returns.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/export/returns?:from&:includeRecentChanges` |  |
| [Export Transfers](actions/export-transfers.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/export/transfers?:from&:includeRecentChanges` |  |
| [Get Access Token](actions/get-access-token.md) | `POST https://{{credentials.authUrl}}/connect/token` |  |
| [Get AP Credits](actions/get-ap-credits.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/ap-credits` | [docs](https://developer.servicetitan.io/docs/api-resources-accounting/) |
| [Get Appointment Assignments](actions/get-appointment-assignments.md) | `GET dispatch/v2/tenant/{{credentials.tenant}}/appointment-assignments` |  |
| [Get Appointment by Id](actions/get-appointment-by-id.md) | `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/appointments/:id` |  |
| [Get Appointments](actions/get-appointments.md) | `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/appointments/` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=Appointments_GetList) |
| [Get Booking Providers](actions/get-booking-providers.md) | `GET crm/v2/tenant/{{credentials.tenant}}/booking-provider-tags` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=BookingProviderTags_GetList) |
| [Get Bookings](actions/get-bookings.md) | `GET crm/v2/tenant/{{credentials.tenant}}/bookings` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Bookings_Create) |
| [Get Business Units](actions/get-business-units.md) | `GET settings/v2/tenant/{{credentials.tenant}}/business-units` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-settings-v2&operation=BusinessUnits_GetList) |
| [Get Campaigns](actions/get-campaigns.md) | `GET https://api.servicetitan.io/marketing/v2/tenant/{{credentials.tenant}}/campaigns` |  |
| [Get Credit Memo](actions/get-credit-memo.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/credit-memos` | [docs](https://developer.servicetitan.io/docs/api-resources-accounting/) |
| [Get Custom Fields For Customer](actions/get-custom-fields-by-customer.md) | `GET /crm/v2/tenant/{{credentials.tenant}}/customers/custom-fields/` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_GetCustomFieldTypes) |
| [Get Custom Fields For Job](actions/get-custom-fields-for-job.md) | `GET /jpm/v2/tenant/{{credentials.tenant}}/jobs/custom-fields/` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_GetCustomFieldTypes) |
| [Get Customer By Id](actions/get-customer-by-id.md) | `GET crm/v2/tenant/{{credentials.tenant}}/customers/:id` |  |
| [Get Customers](actions/get-customers.md) | `GET crm/v2/tenant/{{credentials.tenant}}/customers` |  |
| [Get Discount and Fees](actions/get-discount-and-fees.md) | `GET pricebook/v2/tenant/{{credentials.tenant}}/discounts-and-fees` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-pricebook-v2&operation=DiscountAndFees_GetList) |
| [Get Employees](actions/get-employees.md) | `GET settings/v2/tenant/{{credentials.tenant}}/employees` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-settings-v2&operation=Employees_GetList) |
| [Get Equipment by Id](actions/get-equipment-by-id.md) | `GET pricebook/v2/tenant/{{credentials.tenant}}/equipment/:id` |  |
| [Get Equipments](actions/get-equipments.md) | `GET pricebook/v2/tenant/{{credentials.tenant}}/equipment` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-pricebook-v2&operation=Equipment_GetList) |
| [Get Estimate](actions/get-estimate.md) | `GET sales/v2/tenant/{{credentials.tenant}}/estimates/:estimateId` | [docs](https://developer.servicetitan.io/docs/apis/tenant-salestech-v2/endpoints/Estimates_Get) |
| [Get Estimates](actions/get-estimates.md) | `GET sales/v2/tenant/{{credentials.tenant}}/estimates` | [docs](https://developer.servicetitan.io/docs/apis/tenant-salestech-v2/endpoints/Estimates_GetList) |
| [Get Forms](actions/get-forms.md) | `GET forms/v2/tenant/{{credentials.tenant}}/forms?:from&:includeRecentChanges` |  |
| [Get Forms Submissions](actions/get-forms-submissions.md) | `GET forms/v2/tenant/{{credentials.tenant}}/submissions` |  |
| [Get GL Account Types](actions/get-gl-account-types.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/gl-accounts/types` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_GetTypeList) |
| [Get GL Accounts](actions/get-gl-accounts.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/gl-accounts` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_GetList) |
| [Get Invoices](actions/get-invoices.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/invoices` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-accounting-v2&operation=Invoices_GetList) |
| [Get Invoices By Job Id](actions/get-invoices-by-job-id.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/invoices` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-accounting-v2&operation=Invoices_GetList) |
| [Get Item Receipts](actions/get-item-receipts.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/receipts` |  |
| [Get Job Notes](actions/get-job-notes.md) | `GET jpm/v2/tenant/{{credentials.tenant}}/jobs/:jobId/notes` |  |
| [Get Job Types](actions/get-job-types.md) | `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/job-types` |  |
| [Get Journal Entries](actions/get-journal-entries.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/journal-entries` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/JournalEntries_GetList) |
| [Get Journal Entries Details](actions/get-journal-entries-details.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/journal-entries/:id/details` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/JournalEntries_GetDetails) |
| [Get Journal Entries Summary](actions/get-journal-entries-summary.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/journal-entries/:id/summary` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/JournalEntries_GetSummary) |
| [Get Lead Notes](actions/get-lead-notes.md) | `GET crm/v2/tenant/{{credentials.tenant}}/leads/:leadId/notes` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Leads_GetNotes) |
| [Get Location By Id](actions/get-location-by-id.md) | `GET crm/v2/tenant/{{credentials.tenant}}/locations/:id` |  |
| [Get Locations](actions/get-locations.md) | `GET crm/v2/tenant/{{credentials.tenant}}/locations` |  |
| [Get Material by Id](actions/get-material-by-id.md) | `GET pricebook/v2/tenant/{{credentials.tenant}}/materials/:id` |  |
| [Get Materials](actions/get-materials.md) | `GET pricebook/v2/tenant/{{credentials.tenant}}/materials` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-pricebook-v2&operation=Materials_GetList) |
| [Get Payment Terms](actions/get-payment-terms.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/payment-terms` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/PaymentTerms_GetList) |
| [Get Payment Types](actions/get-payment-types.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/payment-types` |  |
| [Get Payments](actions/get-payments.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/payments` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-accounting-v2&operation=Payments_GetList) |
| [Get Payroll Adjustment By Id](actions/get-payroll-adjustment-by-id.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/payroll-adjustments/:id` | [docs](https://developer.servicetitan.io/docs/apis/tenant-payroll-v2/endpoints/PayrollAdjustments_Get) |
| [Get Payroll Adjustments](actions/get-payroll-adjustments.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/payroll-adjustments` | [docs](https://developer.servicetitan.io/docs/apis/tenant-payroll-v2/endpoints/PayrollAdjustments_GetList) |
| [Get Project](actions/get-project.md) | `GET /jpm/v2/tenant/{{credentials.tenant}}/projects/:id` |  |
| [Get Project Notes](actions/get-project-notes.md) | `GET jpm/v2/tenant/{{credentials.tenant}}/projects/:id/notes` |  |
| [Get Project Statuses](actions/get-project-statuses.md) | `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/project-statuses` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=ProjectStatuses_GetList) |
| [Get Project Sub Statuses](actions/get-project-sub-statuses.md) | `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/project-substatuses` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=ProjectSubStatuses_GetList) |
| [Get Project Types](actions/get-project-types.md) | `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/project-types` |  |
| [Get Projects](actions/get-projects.md) | `GET /jpm/v2/tenant/{{credentials.tenant}}/projects` |  |
| [Get Purchase Orders](actions/get-purchase-orders.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/purchase-orders` |  |
| [Get Report](actions/get-report.md) | `GET reporting/v2/tenant/{{credentials.tenant}}/report-category/:report_category/reports/:reportId` | [docs](https://developer.servicetitan.io/docs/apis/tenant-reporting-v2/endpoints/ReportCategoryReports_Get) |
| [Get Report Category Reports](actions/get-report-category-reports.md) | `POST reporting/v2/tenant/{{credentials.tenant}}/report-category/:category/reports/:reportId/data` | [docs](https://developer.servicetitan.io/docs/apis/tenant-forms-v2/endpoints/Jobs_CreateAttachment) |
| [Get Report Data](actions/get-report-data.md) | `POST reporting/v2/tenant/{{credentials.tenant}}/report-category/:report_category/reports/:reportId/data` | [docs](https://developer.servicetitan.io/docs/apis/tenant-reporting-v2/endpoints/ReportCategoryReports_GetData) |
| [Get Returns](actions/get-returns.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/returns` | [docs](https://developer.servicetitan.io/docs/apis/tenant-inventory-v2/endpoints/Returns_GetList) |
| [Get Services by Id](actions/get-service-by-id.md) | `GET pricebook/v2/tenant/{{credentials.tenant}}/services/:id` |  |
| [Get Services](actions/get-services.md) | `GET pricebook/v2/tenant/{{credentials.tenant}}/services` |  |
| [Get Tasks](actions/get-tasks.md) | `GET taskmanagement/v2/tenant/{{credentials.tenant}}/tasks` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-task-management-v2&operation=Tasks_GetTasks) |
| [Get Tax Zones](actions/get-tax-zones.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/tax-zones` | [docs](https://developer.servicetitan.io/docs/api-resources-accounting/) |
| [Get Technician Payroll Settings](actions/get-technician-payroll-settings.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/technicians/:technician/payroll-settings` | [docs](https://developer.servicetitan.io/docs/apis/tenant-payroll-v2/endpoints/PayrollSettings_GetTechnicianPayrollSettings) |
| [Get Technician Skill](actions/get-technician-skill.md) | `GET dispatch/v2/tenant/{{credentials.tenant}}/technician-skills/:id` | [docs](https://developer.servicetitan.io/docs/apis/tenant-dispatch-v2/endpoints) |
| [Get Technicians](actions/get-technicians.md) | `GET settings/v2/tenant/{{credentials.tenant}}/technicians` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-settings-v2&operation=Technicians_GetList) |
| [Get Transfers](actions/get-transfers.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/transfers` | [docs](https://developer.servicetitan.io/docs/apis/tenant-inventory-v2/endpoints/Transfers_GetList) |
| [Get Vendor AP Credits](actions/get-vendor-ap-credits.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/ap-credits` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/ApCredits_GetList) |
| [Get Vendor Bills](actions/get-vendor-bills.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/inventory-bills` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-accounting-v2&operation=Invoices_GetList) |
| [List Vendors](actions/get-vendors.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/vendors` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-inventory-v2&operation=Vendors_GetList) |
| [Get Well-Known GL Accounts](actions/get-well-known-gl-accounts.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/gl-accounts/well-known` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_GetWellKnownAccounts) |
| [Get Call Reasons](actions/job-booking-get-call-reasons.md) | `GET jbce/v2/tenant/{{credentials.tenant}}/call-reasons` |  |
| [Get Job](actions/job-planning-get-job.md) | `GET jpm/v2/tenant/{{credentials.tenant}}/jobs/:jobId` |  |
| [Get Jobs](actions/job-planning-get-jobs.md) | `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/jobs` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-jpm-v2&operation=Jobs_GetList) |
| [List Activities](actions/list-activities.md) | `GET timesheets/v2/tenant/{{credentials.tenant}}/activities` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-timesheets-v2&operation=ActivitiesControllers_GetList) |
| [List Activity Categories](actions/list-activity-categories.md) | `GET timesheets/v2/tenant/{{credentials.tenant}}/activity-categories` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-timesheets-v2&operation=ActivityTypes_GetList) |
| [List Activity Codes](actions/list-activity-codes.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/activity-codes` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-payroll-v2&operation=Payrolls_GetList) |
| [List Activity Types](actions/list-activity-types.md) | `GET timesheets/v2/tenant/{{credentials.tenant}}/activity-types` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-timesheets-v2&operation=ActivityTypes_GetList) |
| [List AP Bills](actions/list-ap-bills.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/ap-bills` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/ApBills_GetListPaginated) |
| [List Customer Contact](actions/list-customer-contact.md) | `GET crm/v2/tenant/{{credentials.tenant}}/customers/:customerId/contacts` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_GetContactList) |
| [List Customers Contacts](actions/list-customers-contacts.md) | `GET crm/v2/tenant/{{credentials.tenant}}/customers/contacts` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_GetContactList) |
| [List Customers With External Data](actions/list-customers-with-external-data.md) | `GET crm/v2/tenant/{{credentials.tenant}}/customers` | [docs](https://developer.servicetitan.io/docs/apis/tenant-crm-v2/endpoints/Customers_GetList) |
| [List Deposits](actions/list-deposits.md) | `GET accounting/v2/tenant/{{credentials.tenant}}/bank-deposits` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Deposits_GetList) |
| [List Dynamic Set Values](actions/list-dynamic-set-values.md) | `GET reporting/v2/tenant/{{credentials.tenant}}/dynamic-value-sets/:dynamicSetId` | [docs](https://developer.servicetitan.io/docs/apis/tenant-reporting-v2/endpoints/DynamicValueSets_GetDynamicSet) |
| [List Gross Pay Items](actions/list-gross-pay-items.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/gross-pay-items` | [docs](https://developer.servicetitan.io/docs/apis/tenant-payroll-v2/endpoints/GrossPayItems_GetList) |
| [List Inventory Adjustments](actions/list-inventory-adjustments.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/adjustments` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-inventory-v2&operation=Adjustments_GetList) |
| [List Location Contacts](actions/list-location-contacts.md) | `GET crm/v2/tenant/{{credentials.tenant}}/locations/:locationId/contacts` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Locations_GetContactList) |
| [List Memberships](actions/list-memberships.md) | `GET memberships/v2/tenant/{{credentials.tenant}}/memberships` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-memberships-v2&operation=CustomerMemberships_GetList) |
| [List Non-Job Payroll Timesheets](actions/list-non-job-payroll-timesheets.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/non-job-timesheets` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-payroll-v2&operation=Timesheets_GetNonJobTimesheets) |
| [List Payroll](actions/list-payroll.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/payrolls` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-payroll-v2&operation=Payrolls_GetList) |
| [List Payroll by Employee ID](actions/list-payroll-by-employee-id.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/employees/:employeeID/payrolls` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-payroll-v2&operation=Payrolls_GetList) |
| [List Payroll by Technician ID](actions/list-payroll-by-technician-id.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/technicians/:technicianID/payrolls` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-payroll-v2&operation=Payrolls_GetList) |
| [List Payroll Timesheets](actions/list-payroll-timesheets.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/jobs/timesheets` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-payroll-v2&operation=Timesheets_GetJobTimesheetsByJobs) |
| [List Purchase Order Types](actions/list-purchase-order-types.md) | `GET inventory/v2/tenant/{{credentials.tenant}}/purchase-order-types` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-inventory-v2&operation=PurchaseOrderTypes_GetList) |
| [List Report Categories](actions/list-report-categories.md) | `GET reporting/v2/tenant/{{credentials.tenant}}/report-categories` | [docs](https://developer.servicetitan.io/docs/apis/tenant-reporting-v2/endpoints/ReportCategories_GetCategories) |
| [List Reports](actions/list-reports.md) | `GET reporting/v2/tenant/{{credentials.tenant}}/report-category/:report_category/reports` | [docs](https://developer.servicetitan.io/docs/apis/tenant-reporting-v2/endpoints/ReportCategoryReports_GetReports) |
| [List Technician Skills](actions/list-technician-skills.md) | `GET dispatch/v2/tenant/{{credentials.tenant}}/technician-skills` | [docs](https://developer.servicetitan.io/docs/apis/tenant-dispatch-v2/endpoints) |
| [List Timesheet Codes](actions/list-timesheet-codes.md) | `GET payroll/v2/tenant/{{credentials.tenant}}/timesheet-codes` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-payroll-v2&operation=Payrolls_GetList) |
| [Mark AP Bills as Exported](actions/mark-ap-bills-as-exported.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/ap-bills/markasexported` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/ApBills_MarkAsExported) |
| [Mark AP Credits as Exported](actions/mark-ap-credits-as-exported.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/ap-credits/markasexported` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/ApCredits_MarkAsExported) |
| [Mark Invoice as Exported](actions/mark-invoice-as-exported.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/invoices/markasexported` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_MarkAsExported) |
| [Update Vendor Custom Fields](actions/new-action1.md) | `PATCH inventory/v2/tenant/{{credentials.tenant}}/vendors/custom-fields` | [docs](https://developer.servicetitan.io/docs/apis/tenant-inventory-v2/endpoints/Vendors_UpdateCustomFields) |
| [Update Payment Custom Fields](actions/new-action2.md) | `PATCH accounting/v2/tenant/{{credentials.tenant}}/payments/custom-fields` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Payments_UpdateCustomFields) |
| [Add Vendor](actions/post-vendor.md) | `POST inventory/v2/tenant/{{credentials.tenant}}/vendors` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-inventory-v2&operation=Vendors_Create) |
| [Technician Account Action](actions/technician-account-action.md) | `POST settings/v2/tenant/{{credentials.tenant}}/technicians/:id/account-actions` | [docs](https://developer.servicetitan.io/docs/apis/tenant-settings-v2/endpoints/Technicians_AccountActions) |
| [Update AP Bill Custom Fields](actions/update-ap-bill-custom-fields.md) | `PATCH accounting/v2/tenant/{{credentials.tenant}}/ap-bills/custom-fields` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/ApBills_UpdateCustomFields) |
| [Update Costumer](actions/update-costumer.md) | `PATCH crm/v2/tenant/{{credentials.tenant}}/customers/:customerId` |  |
| [Update Customer](actions/update-customer.md) | `PATCH crm/v2/tenant/{{credentials.tenant}}/customers/:id` |  |
| [Update Customer Contact](actions/update-customer-contact.md) | `PATCH crm/v2/tenant/{{credentials.tenant}}/customers/:id/contacts/:contactId` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_UpdateContact) |
| [Update Customer Membership](actions/update-customer-membership.md) | `PATCH memberships/v2/tenant/{{credentials.tenant}}/memberships/:membershipId` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-memberships-v2&operation=CustomerMemberships_Update) |
| [Update Employee](actions/update-employee.md) | `PATCH settings/v2/tenant/{{credentials.tenant}}/employees/:id` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-settings-v2&operation=Employees_GetList) |
| [Update Employee Payroll Settings](actions/update-employee-payroll-settings.md) | `PUT payroll/v2/tenant/{{credentials.tenant}}/employees/:employee/payroll-settings` | [docs](https://developer.servicetitan.io/docs/apis/tenant-payroll-v2/endpoints/PayrollSettings_UpdateEmployeePayrollSettings) |
| [Update GL Account](actions/update-gl-account.md) | `PATCH accounting/v2/tenant/{{credentials.tenant}}/gl-accounts/:id` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/GlAccounts_UpdateAccount) |
| [Update Invoice](actions/update-invoice.md) | `PATCH accounting/v2/tenant/{{credentials.tenant}}/invoices/:id` | [docs](https://tenant-api-credentials-portal-integration.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_UpdateInvoice) |
| [Update Invoice Items](actions/update-invoice-items.md) | `PATCH accounting/v2/tenant/{{credentials.tenant}}/invoices/:invoiceId/items` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_UpdateInvoiceItems) |
| [Update Job](actions/update-job.md) | `PATCH jpm/v2/tenant/{{credentials.tenant}}/jobs/:jobId` | [docs](https://developer.servicetitan.io/docs/apis/tenant-jpm-v2/endpoints/Jobs_Update) |
| [Update Journal Entry Sync Status](actions/update-journal-entry-sync-status.md) | `PATCH accounting/v2/tenant/{{credentials.tenant}}/journal-entries/:id/sync` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/JournalEntries_SyncUpdate) |
| [Update Location](actions/update-location.md) | `PATCH crm/v2/tenant/{{credentials.tenant}}/locations/:id` | [docs](https://developer.servicetitan.io/docs/apis/tenant-crm/endpoints/Locations_Update) |
| [Update Location Contact](actions/update-location-contact.md) | `PATCH crm/v2/tenant/{{credentials.tenant}}/locations/:id/contacts/:contactId` | [docs](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Locations_UpdateContact) |
| [Update Location Tags](actions/update-location-tags.md) | `PATCH crm/v2/tenant/{{credentials.tenant}}/locations/:id` |  |
| [Update Payment](actions/update-payment.md) | `PATCH accounting/v2/tenant/{{credentials.tenant}}/payments/{{paymentId}}` |  |
| [Update Payment Status](actions/update-payment-status.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/payments/status` |  |
| [Update Purchase Order](actions/update-purchase-order.md) | `PATCH inventory/v2/tenant/{{credentials.tenant}}/purchase-orders/:id` | [docs](https://developer.servicetitan.io/docs/apis/tenant-inventory-v2/endpoints/PurchaseOrders_Update) |
| [Update Purchase Order Custom Fields](actions/update-purchase-order-custom-fields.md) | `PATCH inventory/v2/tenant/{{credentials.tenant}}/purchase-orders/custom-fields` | [docs](https://developer.servicetitan.io/docs/apis/tenant-inventory-v2/endpoints/PurchaseOrders_UpdateCustomFields) |
| [Update Technician](actions/update-technician.md) | `PATCH settings/v2/tenant/{{credentials.tenant}}/technicians/:id` | [docs](https://developer.servicetitan.io/docs/apis/tenant-settings-v2/endpoints/Technicians_Update) |
| [Update Technician Payroll Settings](actions/update-technician-payroll-settings.md) | `PUT payroll/v2/tenant/{{credentials.tenant}}/technicians/:technician/payroll-settings` | [docs](https://developer.servicetitan.io/docs/apis/tenant-payroll-v2/endpoints/PayrollSettings_UpdateTechnicianPayrollSettings) |
| [Update Vendor](actions/update-vendor.md) | `PATCH inventory/v2/tenant/{{credentials.tenant}}/vendors/:id` |  |
| [Upload Job Attachment](actions/upload-job-attachment.md) | `POST jpm/v2/tenant/{{credentials.tenant}}/jobs/:id/attachments` | [docs](https://developer.servicetitan.io/docs/apis/tenant-forms-v2/endpoints/Jobs_CreateAttachment) |
| [Writeback Invoice as Exported](actions/writeback-invoice-as-exported.md) | `POST accounting/v2/tenant/{{credentials.tenant}}/invoices/markasexported` | [docs](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_MarkAsExported) |
