# <img src="https://images.mindcloud.co/apps/icons/aspire_1777387133843.png" alt="Aspire logo" width="28" height="28"> Aspire: Universal API

Field service software to drive growth

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aspire/latest
- **Category:** Support / Field Service
- **Actions:** 154
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.youraspire.com/
- **Vendor API docs:** https://guide.youraspire.com/apidocs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Version](actions/get-api-version.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/get-api-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (154)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read |  |
| [List Activity Categories](actions/list-activity-categories.md) | read | Activity categories allow you to provide a further descriptive breakdown for issues and tasks (i.e., for an issue, the category could be… |
| [List Activity Comment Histories](actions/list-activity-comment-histories.md) | read | Retrieves activity comment histories from your Aspire account. |
| [List Activity Contacts](actions/list-activity-contacts.md) | read | Retrieves activity contacts from your Aspire account. |

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [List Addresses](actions/list-addresses.md) | read |  |

### Api Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version](actions/get-api-version.md) | read | Retrieves the current API version from Aspire. |

### Auth

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workers Comps](actions/get-contact-types.md) | read | Retrieve a list of information related to workers' compensation. |
| [List Contact Types](actions/list-contact-types.md) | read | Retrieve a list of contact types for the authenticated account. |

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read |  |
| [Refresh Authorization Token](actions/refresh-authorization-token.md) | read | Refreshes the current authorization token in Aspire. |

### Bank Feed Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Bank Deposits](actions/list-bank-deposits.md) | read |  |

### Catalog Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Catalog Item](actions/create-catalog-item.md) | create | Creates a new catalog item in your Aspire account. |
| [Update Catalog Item](actions/update-catalog-item.md) | update | Updates an existing catalog item in your Aspire account. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List Catalog Item Categories](actions/list-catalog-item-categories.md) | read |  |
| [List Catalog Items](actions/list-catalog-items.md) | read |  |

### Certification

| Action | Operation | Description |
| --- | --- | --- |
| [List Certification Types](actions/list-certification-types.md) | read | Retrieves certification types from your Aspire account. |
| [List Certifications](actions/list-certifications.md) | read | Retrieves certifications from your Aspire account. |

### Clock Time

| Action | Operation | Description |
| --- | --- | --- |
| [Create Clock Time](actions/create-clock-time.md) | create |  |
| [List Clock Times](actions/list-clock-times.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-companies.md) | create | Add a new company. |
| [List Branches](actions/list-branches.md) | read | Retrieve a list of information related to branches in an organization. |
| [List Companies](actions/list-companies.md) | read | Retrieves a list of commercial or enterprise businesses associated with a contact. |
| [List Divisions](actions/list-divisions.md) | read | Retrieve a list of information related to a division or divisions. |
| [List Tax Jurisdictions](actions/list-tax-jurisdictions.md) | read | Retrieve a list of tax jurisdictions. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in your Aspire account. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Add a new contact. |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Employee Incidents](actions/list-employee-incidents.md) | read |  |
| [Update Contact](actions/update-contact.md) | update | Update an existing contact record. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Custom Field](actions/create-contact-custom-field.md) | create | Creates a new contact custom field in your Aspire account. |
| [List Contact Custom Field Definitions](actions/list-contact-custom-field-definitions.md) | read | Retrieves contact custom field definitions from your Aspire account. |
| [List Contact Custom Fields](actions/list-contact-custom-fields.md) | read | Retrieves contact custom fields from your Aspire account. |
| [Update Contact Custom Field](actions/update-contact-custom-field.md) | update | Updates an existing contact custom field in your Aspire account. |

### Division

| Action | Operation | Description |
| --- | --- | --- |
| [List Division Integration Codes](actions/list-division-integration-codes.md) | read | Retrieves division integration codes from your Aspire account. |

### Employee Incident

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Incident Types](actions/list-employee-incident-types.md) | read | Retrieves employee incident types from your Aspire account. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Pay Schedules](actions/list-pay-schedules.md) | read | Retrieves takeoff groups from your Aspire account. |
| [List Roles](actions/list-roles.md) | read | Updates an existing pay code in your Aspire account. |
| [List Users](actions/list-users.md) | read | Creates a new pay code in your Aspire account. |
| [Update User](actions/update-user.md) | update | Modify an existing users Branch Access and Role. Optionally specify a new Password. |

### Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Equipment Reading Log](actions/create-equipment-reading-log.md) | create | Creates a new equipment reading log in your Aspire account. |
| [List Equipment Classes](actions/list-equipment-classes.md) | read | Retrieves equipment classes from your Aspire account. |
| [List Equipment Disposal Reasons](actions/list-equipment-disposal-reasons.md) | read | Retrieves equipment disposal reasons from your Aspire account. |
| [List Equipment Manufacturers](actions/list-equipment-manufacturers.md) | read | Retrieves equipment manufacturers from your Aspire account. |
| [List Equipment Model Service Schedules](actions/list-equipment-model-service-schedules.md) | read | Retrieves equipment model service schedules from your Aspire account. |
| [List Equipment Models](actions/list-equipment-models.md) | read | Retrieves equipment models from your Aspire account. |
| [List Equipment Reading Logs](actions/list-equipment-reading-logs.md) | read | Retrieves equipment reading logs from your Aspire account. |
| [List Equipment Requested Services](actions/list-equipment-requested-services.md) | read | Retrieves equipment requested services from your Aspire account. |
| [List Equipment Service Logs](actions/list-equipment-service-logs.md) | read | Retrieves equipment service logs from your Aspire account. |
| [List Equipment Service Tags](actions/list-equipment-service-tags.md) | read | Retrieves equipment service tags from your Aspire account. |
| [List Equipment Sizes](actions/list-equipment-sizes.md) | read | Retrieves equipment sizes from your Aspire account. |
| [List Equipments](actions/list-equipments.md) | read |  |
| [Update Equipment Reading Log](actions/update-equipment-reading-log.md) | update | Updates an existing equipment reading log in your Aspire account. |

### Expense Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Receipt](actions/approve-receipt.md) | create | Approves an existing Aspire receipt and can optionally receive it at the same time. This is the only post-create update path for a receipt.… |
| [Create Receipt](actions/create-receipt.md) | create | Creates a new receipt in your Aspire account. |
| [List Receipts](actions/list-receipts.md) | read | Lists Aspire receipts using the available OData query parameters. Use this to find existing receipts and inspect fields such as status,… |
| [Receive Receipt](actions/receive-receipt.md) | create | Marks an existing Aspire receipt as received. This action accepts the receipt identifier only and does not perform receipt-level edits. It… |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment File Data](actions/get-attachment-file-data.md) | read | Retrieve a list of information related to an attached file, including the File Data encoded as a base 64 string. |
| [List Attachment Types](actions/list-attachment-types.md) | read |  |
| [List Attachments](actions/list-attachments.md) | read |  |
| [Post Attachment](actions/post-attachment.md) | create |  |

### Invoice Tax

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Taxes](actions/list-invoice-taxes.md) | read | Retrieves invoice taxes from your Aspire account. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Revenues](actions/get-invoice-revenue.md) | read | Retrieves pay codes from your Aspire account. |
| [List Invoice Batches](actions/list-invoice-batches.md) | read | Retrieves invoice batches from your Aspire account. |
| [List Invoices](actions/list-invoices.md) | read |  |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in your Aspire account. |

### Item Allocation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item Allocation](actions/create-item-allocation.md) | create | Creates a new pay code in your Aspire account. |
| [List Item Allocations](actions/list-item-allocations.md) | read |  |
| [Update Item Allocation](actions/update-item-allocation.md) | update |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Statuses](actions/list-job-statuses.md) | read | Retrieves job statuses from your Aspire account. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from your Aspire account. |

### Locality

| Action | Operation | Description |
| --- | --- | --- |
| [Create Locality](actions/create-locality.md) | create | Creates a new locality in your Aspire account. |
| [Update Locality](actions/update-locality.md) | update | Updates an existing locality in your Aspire account. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Locations](actions/list-inventory-locations.md) | read | Retrieves inventory locations from your Aspire account. |

### Object Codes

| Action | Operation | Description |
| --- | --- | --- |
| [List Object Codes](actions/list-object-codes.md) | read | Retrieve a list of information related to object codes. |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Retrieves takeoff groups from your Aspire account. |
| [Create Opportunity](actions/create-new-opportunity.md) | create | Updates an existing pay code in your Aspire account |
| [List Opportunity Service Items](actions/list-oportunity-service-items.md) | read | Individual equipment, labor/subcontractors, or materials within the scope of a service on an estimate. |
| [List Opportunities](actions/list-opportunities.md) | read |  |
| [List Opportunity Service Groups](actions/list-opportunity-service-groups.md) | read |  |
| [List Opportunity Status](actions/list-opportunity-status.md) | read | Retrieves opportunity statuses from your Aspire account. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Lost Reasons](actions/list-opportunity-lost-reasons.md) | read | Retrieves opportunity lost reasons from your Aspire account. |
| [List Opportunity Service Kit Items](actions/list-opportunity-service-kit-items.md) | read | Retrieves opportunity service kit items from your Aspire account. |
| [List Opportunity Services](actions/list-opportunity-services.md) | read |  |

### Opportunity Lost Reason

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity Lost Reason](actions/create-opportunity-lost-reason.md) | create | Creates a new opportunity lost reason in your Aspire account. |
| [Update Opportunity Lost Reason](actions/update-opportunity-lost-reason.md) | update | Updates an existing opportunity lost reason in your Aspire account. |

### Opportunity Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity Tag](actions/create-opportunity-tag.md) | create | Creates a new opportunity tag in your Aspire account. |
| [Delete Opportunity Tag](actions/delete-opportunity-tag.md) | delete | Deletes an existing opportunity tag from your Aspire account. |

### Pay Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pay Codes](actions/create-pay-codes.md) | create | Creates a new pay code in your Aspire account. |
| [Get Pay Codes](actions/get-pay-codes.md) | read | Retrieves pay codes from your Aspire account. |
| [Update Pay Codes](actions/update-pay-codes.md) | update | Updates an existing pay code in your Aspire account. |

### Pay Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Update Pay Schedule](actions/update-pay-schedule.md) | update | Updates an existing pay schedule in your Aspire account. |

### Payment Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Categories](actions/list-payment-categories.md) | read | Retrieves payment categories from your Aspire account. |

### Payment Terms

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Terms](actions/list-payment-terms.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Partial Payment](actions/create-partial-payment.md) | create |  |
| [Create Partial Payment – Stripe to Aspire Sync](actions/create-partial-payment-stripe-to-aspire-sync.md) | create |  |
| [List Payments](actions/list-payments.md) | read |  |
| [List Payments – Stripe to Aspire Sync](actions/list-payments-stripe-to-aspire-sync.md) | read |  |

### Payrolls

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pay Rate](actions/create-pay-rate.md) | create | Creates a new pay code in your Aspire account. |
| [Create Pay Rate Override Pay Codes](actions/create-pay-rate-override-pay-codes.md) | create | Creates a new pay rate override pay code in your Aspire account. |
| [Create Pay Schedule](actions/create-pay-schedule.md) | create |  |
| [List Pay Rate Override Pay Codes](actions/list-pay-rate-override-pay-codes.md) | read | Retrieves pay rate override pay codes from your Aspire account. |
| [List Pay Rates](actions/list-pay-rates.md) | read |  |
| [Update Pay Rate](actions/update-pay-rate.md) | update |  |
| [Update Pay Rate Override Pay Codes](actions/update-pay-rate-override-pay-codes.md) | update | Updates an existing pay rate override pay code in your Aspire account. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property](actions/create-property.md) | create | Create Property |
| [Create Property Availability](actions/create-property-availability.md) | create | Creates a new property availability in your Aspire account. |
| [Create Property Contact](actions/create-property-contact.md) | create | Creates a new property contact in your Aspire account. |
| [List Properties](actions/list-properties.md) | read | List physical locations where work is performed. Click Property for more information. |
| [List Property Availabilities](actions/list-property-availabilities.md) | read | Retrieves property availability records from your Aspire account. |
| [List Property Contacts](actions/list-property-contacts.md) | read |  |
| [List Property Status](actions/list-property-status.md) | read | Retrieves property statuses from your Aspire account. |
| [List Property Types](actions/list-property-types.md) | read |  |
| [Update Property](actions/update-property.md) | update | Updates a Property in Aspire |
| [Update Property Contacts](actions/update-property-contacts.md) | update |  |

### Propertycustomfields

| Action | Operation | Description |
| --- | --- | --- |
| [List Property Custom Field Definitions](actions/list-property-custom-field-definitions.md) | read | Retrieves property custom field definitions from your Aspire account. |
| [List Property Custom Fields](actions/list-property-custom-fields.md) | read |  |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [List Regions](actions/list-regions.md) | read | Retrieves regions from your Aspire account |

### Revenue Variance

| Action | Operation | Description |
| --- | --- | --- |
| [List Revenue Variances](actions/list-revenue-variances.md) | read | Retrieves revenue variances from your Aspire account. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Routes](actions/list-routes.md) | read |  |

### Sales Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Localities](actions/list-localities.md) | read | Retrieves localities from your Aspire account. |
| [List Sales Types](actions/list-sales-types.md) | read | Retrieves sales types from your Aspire account. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read |  |

### Service Tax Override

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Tax Override](actions/create-service-tax-override.md) | create | Creates a new service tax override in your Aspire account. |
| [Update Service Tax Override](actions/update-service-tax-override.md) | update | Updates an existing service tax override in your Aspire account. |

### Service Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Type Integration Codes](actions/list-service-type-integration-codes.md) | read | Retrieves service type integration codes from your Aspire account. |
| [List Service Types](actions/list-service-types.md) | read | Retrieves service types from your Aspire account. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Tags](actions/list-opportunity-tags.md) | read | Retrieves opportunity tags from your Aspire account. |
| [List Opportunity Tags Assignments](actions/list-opportunity-tags-assignments.md) | read | Retrieves opportunity tags from your Aspire account. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in your Aspire account. |

### Tax Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tax Entity](actions/create-tax-entity.md) | create | Creates a new tax entity in your Aspire account. |
| [Update Tax Entity](actions/update-tax-entity.md) | update | Updates an existing tax entity in your Aspire account. |

### Tax Jurisdiction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tax Jurisdiction](actions/create-tax-jurisdiction.md) | create | Creates a new tax jurisdiction in your Aspire account. |
| [Update Tax Jurisdiction](actions/update-tax-jurisdiction.md) | update | Updates an existing tax jurisdiction in your Aspire account. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves takeoff items from your Aspire account. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [List Prospect Ratings](actions/get-prospect-ratings.md) | read |  |

### Unit Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Unit Type](actions/create-unit-type.md) | create | Creates a new unit type in your Aspire account. |
| [List Unit Types](actions/list-unit-types.md) | read | Retrieves unit types from your Aspire account. |
| [Update Unit Type](actions/update-unit-type.md) | update | Updates an existing unit type in your Aspire account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Retrieves pay codes from your Aspire account. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create |  |
| [List Vendors](actions/get-users.md) | read |  |
| [Update Vendor](actions/update-vendor.md) | update |  |

### Work Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create As Needed Work Tickets](actions/create-work-ticket.md) | create |  |
| [Create Work Ticket Time](actions/create-work-ticket-time.md) | create | Creates a new work ticket time in your Aspire account. |
| [List Work Ticket Canceled Reasons](actions/list-work-ticket-canceled-reasons.md) | read | Retrieves work ticket canceled reasons from your Aspire account. |
| [List Work Ticket Items](actions/list-work-ticket-items.md) | read | Retrieves work ticket items from your Aspire account. |
| [List Work Ticket Revenues](actions/list-work-ticket-revenues.md) | read | Total income generated within a work ticket. |
| [List Work Ticket Times](actions/list-work-ticket-times.md) | read | Start and end time for a crew member during a visit for a work ticket. |
| [List Work Ticket Visit Notes](actions/list-work-ticket-visit-notes.md) | read | Retrieves work ticket visit notes from your Aspire account. |
| [List Work Ticket Visits](actions/list-work-ticket-visits.md) | read | Retrieves work ticket visits from your Aspire account. |
| [List Work Tickets](actions/list-work-tickets.md) | read | Retrieves takeoff items from your Aspire account. |
| [Mark Work Ticket As Reviewed](actions/mark-work-ticket-as-reviewed.md) | update | Marks a work ticket as reviewed in your Aspire account. |

### Workers Comp

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workers Comp](actions/create-workers-comp.md) | create | Creates a new workers comp record in your Aspire account. |
| [Update Workers Comp](actions/update-workers-comp.md) | update | Updates an existing workers comp record in your Aspire account. |

