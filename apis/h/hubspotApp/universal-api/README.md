# <img src="https://images.mindcloud.co/apps/icons/hub-spot-new_1772820785990.png" alt="HubSpot logo" width="28" height="28"> HubSpot: Universal API

Manage contacts, track deals, run campaigns, and support customers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hubspotApp/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 98
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hubspot.com/
- **Vendor API docs:** https://developers.hubspot.com/docs/api-reference/latest/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (98)

### Account Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account details from HubSpot. |

### Association

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Association](actions/delete-association.md) | delete | Deletes an association between HubSpot records. |
| [List Associations](actions/list-associations.md) | read | Retrieves associations for a HubSpot record. |

### Business Unit

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Units for User](actions/list-business-units-for-user.md) | read | Retrieves business units for a HubSpot user. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in HubSpot. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Listings (v2026-03)](actions/create-listings-v202603.md) | update | Creates a listing in HubSpot. |
| [Delete Company by ID](actions/delete-company-by-id.md) | delete | Deletes an existing company from HubSpot. |
| [Get Company by ID](actions/get-company-by-id.md) | read | Retrieves a company from HubSpot by ID. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from HubSpot. |
| [List Contact Companies](actions/list-contact-companies.md) | read | Retrieves companies associated with a HubSpot contact. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in HubSpot. |
| [Update Company by ID](actions/update-company-by-id.md) | update | Updates an existing company in HubSpot. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Read Contacts](actions/batch-read-contacts.md) | read | Retrieves contacts from HubSpot in a batch. |
| [Batch Upsert Contacts](actions/batch-upsert-contacts.md) | update |  |
| [Delete Contact by ID](actions/delete-contact-by-id.md) | delete | Deletes an existing contact from HubSpot. |
| [Get Contact by ID](actions/get-contact-by-id.md) | read | Retrieves a contact from HubSpot by ID. |
| [Get Object Record by ID](actions/get-listing-by-id.md) | read | Retrieves a listing from HubSpot by ID. |
| [List Company Contacts](actions/list-company-contacts.md) | read | Retrieves contacts associated with a HubSpot company. |
| [List Company Contacts v2026-03](actions/list-company-contacts-v202603.md) | read | Retrieves company contacts from HubSpot using the 2026-03 API. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from HubSpot. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in HubSpot. |
| [Search Files](actions/search-files.md) | read | Finds files in HubSpot. |
| [Update Contact by ID](actions/update-contact-by-id.md) | update | Updates an existing contact in HubSpot. |
| [Upload Files](actions/upload-files.md) | read | Uploads a file to HubSpot. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in HubSpot. |

### Custom Object

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Object Records](actions/list-custom-object-records.md) | read |  |
| [Update Custom Object Record](actions/update-custom-object-record.md) | update | Updates a custom object record in HubSpot. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in HubSpot. |
| [Update Deal by ID](actions/update-deal-by-id.md) | update | Updates an existing deal in HubSpot. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal by ID](actions/get-deal-by-id.md) | read | Retrieves a deal from HubSpot by ID. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from HubSpot. |
| [Search Deals](actions/search-deals.md) | read | Finds deals in HubSpot. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email](actions/get-email.md) | read | Retrieves an email activity from HubSpot by ID. |
| [List Emails](actions/list-emails.md) | read | Retrieves email activities from HubSpot. |

### Engagement

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Read Engagements](actions/batch-read-engagements.md) | read | Retrieves engagement records from HubSpot in a batch. |
| [Create Engagement](actions/create-engagement.md) | create | Creates a new engagement record in HubSpot. |
| [Search Engagements](actions/search-engagements.md) | read | Finds engagement records in HubSpot. |
| [Update Engagement by ID](actions/update-engagement-by-id.md) | update | Updates an existing engagement record in HubSpot. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Details](actions/get-file-details.md) | read | Retrieves file details from HubSpot. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from HubSpot. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Search Invoices](actions/search-invoices.md) | read | Finds invoices in HubSpot. |
| [Update Invoice by ID](actions/update-invoice-by-id.md) | update | Updates an existing invoice in HubSpot. |

### Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Read Line Items](actions/batch-read-line-items.md) | read | Retrieves line items from HubSpot in a batch. |
| [Create Line Item](actions/create-line-item.md) | create | Creates a new line item in HubSpot. |
| [List Deal Line Items](actions/list-deal-line-items.md) | read | Retrieves line items associated with a HubSpot deal. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in HubSpot. |
| [Search Lists](actions/search-lists.md) | read | Finds lists in HubSpot. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Read Notes](actions/batch-read-notes.md) | read | Retrieves notes from HubSpot in a batch. |

### Object Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Create Object Schema](actions/create-object-schema.md) | create | Creates a new object schema in HubSpot. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Create Orders](actions/batch-create-orders.md) | create | Creates new orders in HubSpot in a batch. |
| [Search Orders](actions/search-orders.md) | read | Finds orders in HubSpot. |

### Owner

| Action | Operation | Description |
| --- | --- | --- |
| [Get Owner](actions/get-owner.md) | read | Retrieves an owner from HubSpot by ID. |
| [List Owners](actions/list-owners.md) | read | Retrieves owners from HubSpot. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline by ID](actions/get-pipeline-by-id.md) | read | Retrieves a pipeline from HubSpot by ID. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from HubSpot. |

### Pipeline Stage

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline Stage](actions/create-pipeline-stage.md) | create |  |
| [Get Pipeline Stage by ID](actions/get-pipeline-stage-by-id.md) | read | Retrieves a pipeline stage from HubSpot by ID. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in HubSpot. |
| [Search Products](actions/search-products.md) | read | Finds products in HubSpot. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Project by ID](actions/archive-project-by-id.md) | delete |  |
| [Batch Read Projects](actions/batch-read-projects.md) | read |  |
| [Batch Update Projects](actions/batch-update-projects.md) | update |  |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project by ID](actions/get-project-by-id.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Search Projects](actions/search-projects.md) | read |  |
| [Update Project by ID](actions/update-project-by-id.md) | update |  |

### Properties

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Create Properties](actions/create-a-batch-of-properties.md) | create | Create a batch of properties using the same rules as when creating an individual property. |

### Properties > Property Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Property Groups](actions/list-property-groups.md) | read | Read all existing property groups for the specified object type and HubSpot account. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property](actions/create-property.md) | create | Creates a new property in HubSpot. |
| [Delete Property](actions/delete-property.md) | delete | Deletes an existing property from HubSpot. |
| [Get Company Industries](actions/get-company-industries.md) | read | Retrieves the company industry property from HubSpot. |
| [Get Property Details](actions/get-property-details.md) | read | Retrieves property details from HubSpot. |
| [Get Shipping Method](actions/get-shipping-method.md) | read | Retrieves the shipping method property from HubSpot. |
| [List Properties](actions/list-properties.md) | read | Retrieves properties from HubSpot. |

### Property Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Property Group](actions/create-a-property-group.md) | create | Create and return a copy of a new property group. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in HubSpot. |
| [Get Quote by ID](actions/get-quote-by-id.md) | read | Retrieves a quote from HubSpot by ID. |
| [List Deal Quotes](actions/list-deal-quotes.md) | read | Retrieves quotes associated with a HubSpot deal. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription by ID](actions/get-subscription-by-id.md) | read |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Search Subscriptions](actions/search-subscriptions.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Task by ID](actions/archive-task-by-id.md) | delete |  |
| [Associate Task with Project](actions/associate-task-with-project.md) | update |  |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task by ID](actions/get-task-by-id.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Remove Task from Project](actions/remove-task-from-project.md) | update |  |
| [Search Tasks](actions/search-tasks.md) | read |  |
| [Update Task by ID](actions/update-task-by-id.md) | update |  |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Ticket by ID](actions/delete-ticket-by-id.md) | delete | Deletes an existing ticket from HubSpot. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Get Tickets](actions/batch-get-tickets.md) | read | Retrieves tickets in batches from HubSpot. |
| [Get Ticket by ID](actions/get-ticket-by-id.md) | read | Retrieves a ticket from HubSpot by ID. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from HubSpot. |
| [Search Tickets](actions/search-tickets.md) | read | Finds tickets in HubSpot. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User](actions/add-user.md) | create | Creates a new user in HubSpot. |
| [Get User](actions/get-user.md) | read | Retrieves a user from HubSpot by ID. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from HubSpot. |

