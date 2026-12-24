# ServiceTitan Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model ServiceTitan expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-ap-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## ServiceTitan actions that support pagination

- [Create Customer](actions/create-customer.md)
- [Get AP Credits](actions/get-ap-credits.md)
- [Get Appointment Assignments](actions/get-appointment-assignments.md)
- [Get Appointments](actions/get-appointments.md)
- [Get Bookings](actions/get-bookings.md)
- [Get Business Units](actions/get-business-units.md)
- [Get Campaigns](actions/get-campaigns.md)
- [Get Custom Fields For Customer](actions/get-custom-fields-by-customer.md)
- [Get Custom Fields For Job](actions/get-custom-fields-for-job.md)
- [Get Customer By Id](actions/get-customer-by-id.md)
- [Get Customers](actions/get-customers.md)
- [Get Discount and Fees](actions/get-discount-and-fees.md)
- [Get Employees](actions/get-employees.md)
- [Get Equipments](actions/get-equipments.md)
- [Get Estimates](actions/get-estimates.md)
- [Get GL Accounts](actions/get-gl-accounts.md)
- [Get Invoices](actions/get-invoices.md)
- [Get Invoices By Job Id](actions/get-invoices-by-job-id.md)
- [Get Item Receipts](actions/get-item-receipts.md)
- [Get Job Types](actions/get-job-types.md)
- [Get Journal Entries](actions/get-journal-entries.md)
- [Get Journal Entries Summary](actions/get-journal-entries-summary.md)
- [Get Locations](actions/get-locations.md)
- [Get Materials](actions/get-materials.md)
- [Get Payment Types](actions/get-payment-types.md)
- [Get Payments](actions/get-payments.md)
- [Get Payroll Adjustments](actions/get-payroll-adjustments.md)
- [Get Project](actions/get-project.md)
- [Get Project Statuses](actions/get-project-statuses.md)
- [Get Project Sub Statuses](actions/get-project-sub-statuses.md)
- [Get Project Types](actions/get-project-types.md)
- [Get Projects](actions/get-projects.md)
- [Get Purchase Orders](actions/get-purchase-orders.md)
- [Get Report Data](actions/get-report-data.md)
- [Get Returns](actions/get-returns.md)
- [Get Services by Id](actions/get-service-by-id.md)
- [Get Services](actions/get-services.md)
- [Get Tasks](actions/get-tasks.md)
- [Get Technicians](actions/get-technicians.md)
- [Get Vendor AP Credits](actions/get-vendor-ap-credits.md)
- [Get Vendor Bills](actions/get-vendor-bills.md)
- [List Vendors](actions/get-vendors.md)
- [Get Call Reasons](actions/job-booking-get-call-reasons.md)
- [Get Jobs](actions/job-planning-get-jobs.md)
- [List Activities](actions/list-activities.md)
- [List AP Bills](actions/list-ap-bills.md)
- [List Customer Contact](actions/list-customer-contact.md)
- [List Customers Contacts](actions/list-customers-contacts.md)
- [List Customers With External Data](actions/list-customers-with-external-data.md)
- [List Deposits](actions/list-deposits.md)
- [List Dynamic Set Values](actions/list-dynamic-set-values.md)
- [List Gross Pay Items](actions/list-gross-pay-items.md)
- [List Location Contacts](actions/list-location-contacts.md)
- [List Memberships](actions/list-memberships.md)
- [List Payroll](actions/list-payroll.md)
- [List Payroll by Employee ID](actions/list-payroll-by-employee-id.md)
- [List Purchase Order Types](actions/list-purchase-order-types.md)
- [List Report Categories](actions/list-report-categories.md)
- [List Reports](actions/list-reports.md)
- [List Technician Skills](actions/list-technician-skills.md)
- [Update Costumer](actions/update-costumer.md)
- [Update Customer](actions/update-customer.md)
