# <img src="https://images.mindcloud.co/apps/icons/alto_1776796431716.png" alt="Alto logo" width="28" height="28"> Alto: Universal API

Alto is a cloud-based estate agency and property-management platform for UK sales, lettings, contacts, tenancies, appointments, documents, and related branch operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/alto/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.altosoftware.co.uk/
- **Vendor API docs:** https://developers.vebraalto.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Branches](actions/get-branches.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-branches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves an appointment from Alto by ID and instance. |
| [Get Negotiator Appointments](actions/get-negotiator-appointments.md) | read | Retrieves negotiator appointments from Alto within a selected time range. |

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Branch](actions/get-branch.md) | read | Retrieves a branch from Alto by ID. |
| [Get Branches](actions/get-branches.md) | read | Retrieves branch records from your Alto account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Contacts](actions/get-all-contacts.md) | read | Retrieves all contact records from your Alto account. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Alto by ID. |
| [Get Contacts](actions/get-contacts.md) | read | Retrieves contacts from Alto by IDs. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Alto by search criteria. |

### Contact Relationship

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Relationships](actions/get-contact-relationships.md) | read | Retrieves contact relationships from Alto by contact ID. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Documents](actions/get-documents.md) | read | Finds documents in Alto by linked record or media type. |
| [Get Inventory Documents](actions/get-inventory-documents.md) | read | Retrieves documents for an inventory item in Alto. |

### Document Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Content](actions/get-document-content.md) | read | Retrieves document content from Alto by document ID. |

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Inventory](actions/filter-inventory.md) | read | Finds inventory items in Alto by filter criteria. |
| [Get Inventory](actions/get-inventory.md) | read | Retrieves inventory records from your Alto account. |
| [Get Inventory Item](actions/get-inventory-item.md) | read | Retrieves an inventory item from Alto by ID. |
| [Get Inventory Items](actions/get-inventory-items.md) | read | Retrieves inventory items from Alto by IDs. |
| [Search Inventory](actions/search-inventory.md) | read | Finds inventory items in Alto by search criteria. |

### Landlord

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Landlords](actions/get-inventory-landlords.md) | read | Retrieves landlords for an inventory item in Alto. |
| [Get Landlords](actions/get-landlords.md) | read | Retrieves landlord records from your Alto account. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Alto by ID. |
| [Get Leads](actions/get-leads.md) | read | Retrieves lead records from your Alto account. |

### Marketing Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Marketing Preferences](actions/get-contact-marketing-preferences.md) | read | Retrieves contact marketing preferences from Alto by contact ID. |

### Meter Reading

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenancy Meter Readings](actions/get-tenancy-meter-readings.md) | read | Retrieves tenancy meter readings from Alto. |

### Negotiator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Negotiator](actions/get-negotiator.md) | read | Retrieves a negotiator from Alto by ID. |
| [Get Negotiators](actions/get-negotiators.md) | read | Retrieves negotiator records from your Alto account. |

### Owner

| Action | Operation | Description |
| --- | --- | --- |
| [Get Owners](actions/get-owners.md) | read | Retrieves owner records from your Alto account. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Person](actions/get-contact-person.md) | read | Retrieves a contact person from Alto by contact and person ID. |
| [Get Contact Persons](actions/get-contact-persons.md) | read | Retrieves contact persons from Alto by contact ID. |

### Property Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Property Listing Images](actions/get-property-listing-images.md) | read | Retrieves property image metadata from Alto. |

### Property Listing

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Listings](actions/filter-listings.md) | read | Finds property listings in Alto by filter criteria. |
| [Get Property Listing](actions/get-property-listing.md) | read | Retrieves a property listing from Alto by property ID. |
| [Get Property Listings](actions/get-property-listings.md) | read | Retrieves property listings from Alto by property IDs. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier from Alto by ID. |
| [Get Suppliers](actions/get-suppliers.md) | read | Retrieves supplier records from your Alto account. |

### Tenancy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Tenancies](actions/get-inventory-tenancies.md) | read | Retrieves tenancies for an inventory item in Alto. |
| [Get Tenancies](actions/get-tenancies.md) | read | Retrieves tenancy records from your Alto account. |
| [Get Tenancy](actions/get-tenancy.md) | read | Retrieves a tenancy from Alto by ID. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenancy Tenant IDs](actions/get-tenancy-tenant-ids.md) | read | Retrieves tenant IDs for a tenancy in Alto. |

### Valuation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Valuations](actions/get-valuations.md) | read | Retrieves valuations from Alto by created date range. |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Work Order](actions/get-work-order.md) | read | Retrieves a work order from Alto by ID. |

